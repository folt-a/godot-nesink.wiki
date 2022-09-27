将来決まる 1 つの結果とその状態を表します。

```mermaid
sequenceDiagram
participant Userland
participant Nesinkrona

Userland->>Nesinkrona: Async を作成 (非同期的な処理を Async に変換)
Nesinkrona->>Userland: Async を返す
loop
Nesinkrona->>Nesinkrona: await する
end
Note right of Nesinkrona: 非同期的な処理は Nesinkrona 側でスケジュールされ、その結果が決まるまでの責任を Nesinkrona が持ちます。<br />Userland から非同期的な処理を Nesinkrona へ委譲すると即座に Async という制御インターフェイスを返し、<br />Userland はこのインターフェイスを通じ任意のタイミングで結果を待機することができるようになります。
Userland->>Nesinkrona: Async を await する
Nesinkrona-->>Userland: Async を await する
```

Nesinkrona では、Nesinkrona (Async) 側に委譲されたシグナルやコルーチンは Userland から待機されるまで Userland の処理をブロックしない設計になっています。

<br />

```GDScript
var result = await _coro()
```

このような await によるシグナルやコルーチンの待機を、その開始 (Async 作成) と:

```GDScript
var async = Async.from(_coro)
```

完了の待機 (async.wait() 呼び出し):

```GDScript
var result = await async.wait()
```

へと分離することにより任意のタイミングで await できるようにします。

<br />

よってこのクラスは現状の await に関するいくつかの問題を解決します:

* await なしでコルーチンを呼び出したとき (コールバックやシグナルを通さないと) 結果を得ることができない。
* コルーチンを await している間 (await なしのコルーチンを開始しないと) ほかの処理を行うことができない。
* シグナルを await している間 (await なしのコルーチンを開始しないと) ほかの処理を行うことができない。

さらに Async を await を書かずに効率よく合流/継続させることができます。これは以下の結果をもたらします:

* コールバックや合流条件を制御するコードが無く/少なくなるためコードの見通しがよくなる。
* await する箇所が減るため同時実行性を保ちやすくなる。

<br />

## 状態

シグナルやコルーチンから Async を作成すると、Async は内部で状態を設定します。Pending, Completed, Canceled という 3 種類の状態があります。

```mermaid
graph LR
PENDING[<b>Pending</b><br />待機中] --> COMPLETED[<b>Completed</b><br />完了した]
PENDING --> CANCELED[<b>Canceled</b><br />キャンセルされた]
```

<br />

### Pending

シグナルから作成した場合はまだ発火していないことを表し、コルーチンから作成した場合はまだ処理を返していないことを表します。

この状態にあるとき:

- `is_pending` プロパティは真を返します。

<br />

### Completed

一度この状態になると別の状態に遷移することは決してありません。シグナルから作成した場合は発火しそのシグナル引数を状態として保存したことを表し、コルーチンから作成した場合は戻り値を保存したことを表します。結果が準備できているため `wait()` メソッドを通して取得できる状態です。

この状態にあるとき:

- `is_completed` プロパティは真を返します。
- `wait()` メソッドを待機すると保存されている結果を返します。

<br />

### Canceled

一度この状態になると別の状態に遷移することは決してありません。これは、主に `wait()` メソッドの第 1 引数で指定した `Cancel` により外部からキャンセルされたことを表します。一部の Async はこれ以外の理由でキャンセルされた状態になることがあります。

この状態にあるとき:

- `is_canceled` プロパティは真を返します。
- `wait()` メソッドを待機すると必ず null を返します。

<br />

## 結果

シグナルから作成した場合はそのシグナル引数が、コルーチンから作成した場合は戻り値が結果となります。状態が Completed の場合のみ、結果を `wait()` を待機することによって取得することができます。null も含めて、任意の型を結果とすることができますが、Async インスタンス 1 つ毎に、一度しか設定できません。

<br />

# Async のプロパティ

Async クラスは状態を取得するプロパティを公開します。

<br />

### `is_pending: bool`

この Async の状態が Pending であるとき真を返します。

### `is_completed: bool`

この Async の状態が Completed であるとき真を返します。

### `is_canceled: bool`

この Async の状態が Canceled であるとき真を返します。

<br />

# Async のメソッド

Async クラスは Async を作成するためのいくつかの静的メソッドとインスタンスメソッドを公開します。
`wait*()` というメソッドは await し結果を待ちます。
それ以外のメソッドはすべて即座に新たな Async を返します。

<br />

### `wait(cancel: Cancel = null) -> Variant`

この Async の結果を取得します。

- 状態が Pending である場合、Completed になるまで待機してから結果を返します。
- 状態が既に Canceled であるか、もしくは待機中に Canceled になったときは null を返します。

```mermaid
flowchart LR
subgraph Async
VALUE_A(1234)
ACTION(("wait()"))
end
VALUE_A --> ACTION
ACTION --> VALUE_B(1234)
```

- `cancel` には Cancel を指定することができます。この Async の状態が Pending だった場合、Cancel によりキャンセルすることができます。
- 結果は不変です。一度決まると変化することはありません。

```GDScript
var async = Async.delay(1.0)
print(await async.wait()) # 1.0
```

<br />

### `then(coroutine: Callable, cancel: Cancel = null) -> Async`

この Async が Completed になった場合、続けて指定したコルーチン (もしくは関数) を呼び出す新たな Async を作成します。

```mermaid
flowchart LR
subgraph Async
VALUE_A(1234)
COROUTINE(("then()"))
end
subgraph New
VALUE_B("'abcd'")
end

COROUTINE_A[[coroutine]]
COROUTINE_A-->COROUTINE
VALUE_A -.->COROUTINE_A
COROUTINE_A-.->VALUE_B
VALUE_A --> COROUTINE
COROUTINE --> New
```

- `coroutine` は、前の結果を第 1 引数として受け取るコルーチンもしくは関数である必要があります。
- `coroutine` の戻り値はそのまま新たな Async の結果となり、何も return しなかった場合 null が設定されます。

```GDScript
var async = Async.delay(2.0).then(func(result): return result * 4.0)
print(await async.wait()) # 8.0
```

<br />

### `then_callback(coroutine: Callable, cancel: Cancel = null) -> Async`

この Async が Completed になった場合、続けて指定したコルーチン (もしくは関数) を呼び出す新たな Async を作成します。

- `coroutine` は、前の結果を第 1 引数、Callable 型の第 2, 3 引数を受け取るコルーチンもしくは関数である必要があります。
- `coroutine` の戻り値は評価されず、引数として受け取った Callable を呼び出すことにより設定します:

```GDScript
var async = Async.delay(2.0).then_callback(func(result, set: Callable, cancel: Callable) -> void:
    # set を呼び出すと結果が設定されます
    set.call(result * 4.0)
    # cancel を呼び出すとキャンセルされます
    cancel.call()
)
print(await async.wait()) # 8.0
```

<br />

### `unwrap(depth := 1, cancel: Cancel = null) -> Async`

この Async の結果が Async である場合、その結果が設定された新たな Async を作成します。

```mermaid
flowchart LR
subgraph Async
subgraph Result
VALUE_A(1234)
end
ACTION(("unwrap()"))
end
subgraph New
VALUE_B(1234)
end
Result --> ACTION
ACTION --> New
```

- `depth` はアンラップする回数を表し、アンラップできない (Async ではない) 結果となるまで繰り返します。

<br />

### `completed(result = null) -> Async` (static)

状態が既に Completed となっている Async を作成します。

<br />

### `canceled() -> Async` (static)

状態が既に Canceled となっている Async を作成します。

<br />

### `from(coroutine: Callable) -> Async` (static)

コルーチン (もしくは関数) から Async を作成します。Async インスタンスを返した段階でコルーチンは開始されています。

```mermaid
flowchart LR
ACTION(("Async.from()"))
CORO_A[["coroutine"]]
subgraph Async
VALUE_B(1234)
end
CORO_A --> ACTION
CORO_A -.-> VALUE_B
ACTION --> Async
```



- `coroutine` は、引数を受け取らないコルーチンもしくは関数である必要があります。
- `coroutine` の戻り値はそのまま結果となり、何も return しなかった場合 null が設定されます。

<br />

### `from_callback(coroutine: Callback) -> Async` (static)

コルーチン (もしくは関数) から Async を作成します。Async インスタンスを返した段階でコルーチンは開始されています。

```mermaid
flowchart LR
ACTION(("Async.from_callback()"))
subgraph Coroutine
direction TB
CORO_A[[coroutine]] -.-> ARG_A(set_result)
CORO_A -.-> ARG_B(cancel)
end
subgraph Async
VALUE_B(1234)
end
ARG_A -.-> VALUE_B
CORO_A --> ACTION
ACTION --> Async
```



- `coroutine` は、Callable 型の引数を 2 つ受け取ります。
- `coroutine` の戻り値は評価されず、引数として受け取った Callable を呼び出すことにより設定します:

```GDScript
var async = Async.from_callback(func(set_result: Callable, cancel: Callable) -> void:
    # set_result を呼び出すと結果が設定されます
    set_result.call(1234)
    # cancel を呼び出すとキャンセルされます
    cancel.call()
)
```

set_result もしくは cancel は最初の呼び出しのみ有効です。2 回目以降は呼び出しても効果がありません。

<br />

### `from_signal(signal: Signal, signal_argc := 0) -> Async` (static)

シグナルから Async を作成します。

```mermaid
flowchart LR
ACTION(("Async.from_signal()"))
SIGNAL_A[[Signal]]
subgraph Async
VALUE_B("[1234]")
end
SIGNAL_A --> ACTION
SIGNAL_A -.-> VALUE_B
ACTION --> Async
```



- `signal_argc` には `signal` シグナル引数の数を指定します。間違えるとシグナルを正しく受け取れません。
- 結果はシグナル引数を配列に格納したものになります。

<br />

### `from_signal_name(object: Object, signal_name: StringName, signal_argc := 0) -> Async` (static)

シグナルから Async を作成します。

```mermaid
flowchart LR
ACTION(("Async.from_signal_name()"))
OBJECT_A["object"]
SIGNAL_A["'signal_name'"]
subgraph Async
VALUE_B("[1234]")
end
SIGNAL[[Signal]]
OBJECT_A --> SIGNAL
SIGNAL_A --> SIGNAL
SIGNAL -.-> VALUE_B
SIGNAL --> ACTION
ACTION --> Async
```



- `object` が持つ、`signal_name` という名前のシグナル、という形で指定します。
- `signal_argc` には `signal` シグナル引数の数を指定します。間違えるとシグナルを正しく受け取れません。
- 結果はシグナル引数を配列に格納したものになります。

<br />

### `delay(timeout: float) -> Async` (static)

タイムアウトすると完了する Async を作成します。

- `timeout` は秒単位で指定します。
- `timeout` が結果となります。

```GDScript
var async = Async.delay(1.0)
await async.wait()
print("1 秒経った")
```

<br />

### `delay_msec(timeout: float) -> Async` (static)

タイムアウトすると完了する Async を作成します。

- `timeout` はミリ秒単位で指定します。
- `timeout` を秒単位にしたものが結果となります。

<br />

### `delay_usec(timeout: float) -> Async` (static)

タイムアウトすると完了する Async を作成します。

- `timeout` はマイクロ秒単位で指定します。
- `timeout` を秒単位にしたものが結果となります。

<br />

### `all(drains: Array, cancel: Cancel = null) -> Async` (static)

`drains` で指定したすべての Async (など) の状態が Completed になるまで待機する Async を作成します。

```mermaid
flowchart LR
subgraph Drain #1
VALUE_A(1234)
end
subgraph Drain #2
VALUE_B("'abcd'")
end
subgraph Drain #3
VALUE_C(true)
end
VALUE_A --> ACTION(("Async.all()"))
VALUE_B --> ACTION
VALUE_C --> ACTION
subgraph Output
VALUE_D("[1234, 'abcd', true]")
end
ACTION --> Output
```

- `drains` の成分には Async や値を指定でき、値は状態が Completed である Async として評価されます。
- `cancel` は `drains` に含まれる Async の `wait()` に渡されます。
- `drains` のすべての成分の状態が Completed として評価された場合、結果は `drains` の成分をそれぞれを待機し結果を同じ順序で配列に格納したものになります。
- `drains` の成分の状態が 1 つでも Canceled として評価されると、作成された Async の状態は Canceled となります。

```GDScript
var async = Async.all([
    Async.delay(1.0),
    Async.from(func(): return true),
    "SUP!",
])
print(await async.wait()) # [1.0, true, "SUP!"]
```

<br />

### `all_settled(drains: Array, cancel: Cancel = null) -> Async` (static)

`drains` で指定したすべての Async (など) の状態が Completed もしくは Canceled になるまで待機する Async を作成します。

```mermaid
flowchart LR
subgraph Drain #1
VALUE_A(1234)
end
subgraph Drain #2
VALUE_B("'abcd'")
end
subgraph Drain #3
VALUE_C(true)
end
VALUE_A --> ACTION(("Async.all_settled()"))
VALUE_B --> ACTION
VALUE_C --> ACTION
subgraph Output
subgraph Async #1
VALUE_D(1234)
end
subgraph Async #2
VALUE_E("'abcd'")
end
subgraph Async #3
VALUE_F(true)
end
end
ACTION --> Output
```

- `drains` の成分には Async や値を指定でき、値は状態が Completed である Async として評価されます。
- `cancel` は `drains` に含まれる Async の `wait()` に渡されます。
- `drains` のすべての成分の状態が Completed もしくは Canceled として評価された場合、結果は `drains` の成分をそれぞれを待機しその Async を同じ順序で配列に格納したものになります。

```GDScript
var async = Async.all_settled([
    Async.delay(1.0),
    Async.canceled(),
    "SUP!",
])
print(await async.wait()) # [<Async>(completed), <Async>(canceled), <Async>(completed)]
```

<br />

### `any(drains: Array, cancel: Cancel = null) -> Async` (static)

`drains` で指定したどれか 1 つの Async (など) の状態が Completed になるまで待機する Async を作成します。

```mermaid
flowchart LR

subgraph Drain #1
VALUE_A(1234)
end
subgraph Drain #2
VALUE_B("'abcd'")
end
subgraph Drain #3
VALUE_C(true)
end

VALUE_A --> ACTION(("Async.any()"))
VALUE_B --> ACTION
VALUE_C --> ACTION

subgraph Output
VALUE_D(1234)
end

ACTION --> Output
```

- `drains` の成分には Async や値を指定でき、値は状態が Completed である Async として評価されます。
- `cancel` は `drains` に含まれる Async の `wait()` に渡されます。
- `drains` のどれか 1 つの成分の状態が Completed として評価された場合、結果はその成分を待機した結果になります。
- `drains` が空かもしくはすべての成分の状態が Canceled として評価されると、作成された Async の状態は Canceled となります。

<br />

### `race(drains: Array, cancel: Cancel = null) -> Async` (static)

`drains` で指定したどれか 1 つの Async (など) の状態が Completed もしくは Canceled になるまで待機する Async を作成します。

```mermaid
flowchart LR

subgraph Drain #1
VALUE_A(1234)
end
subgraph Drain #2
VALUE_B("'abcd'")
end
subgraph Drain #3
VALUE_C(true)
end

VALUE_A --> ACTION(("Async.race()"))
VALUE_B --> ACTION
VALUE_C --> ACTION

subgraph Output
subgraph Async
VALUE_D(1234)
end
end

ACTION --> Output
```

- `drains` の成分には Async や値を指定でき、値は状態が Completed である Async として評価されます。
- `cancel` は `drains` に含まれる Async の `wait()` に渡されます。
- `drains` のどれか 1 つの成分の状態が Completed もしくは Canceled として評価された場合、結果はその Async になります。
- `drains` が空だと assert に弾かれます。

<br />

### `wait_delay(timeout: float, cancel: Cancel = null) -> Variant` (static)

タイムアウトするまで待機します。以下と同じです:

```GDScript
func Async_wait_delay(timeout: float, cancel: Cancel = null):
    return await Async.delay(timeout).wait(cancel)
```

<br />

### `wait_delay_msec(timeout: float, cancel: Cancel) -> Variant` (static)

タイムアウトするまで待機します。以下と同じです:

```GDScript
func Async_wait_delay_msec(timeout: float, cancel: Cancel = null):
    return await Async.delay_msec(timeout).wait(cancel)
```

<br />

### `wait_delay_usec(timeout: float, cancel: Cancel = null) -> Variant` (static)

タイムアウトするまで待機します。以下と同じです:

```GDScript
func Async_wait_delay_usec(timeout: float, cancel: Cancel = null):
    return await Async.delay_usec(timeout).wait(cancel)
```

<br />

### `wait_all(drains: Array, cancel: Cancel = null) -> Variant` (static)

`drains` で指定したすべての Async (など) の状態が Completed になるまで待機します。以下と同じです:

```GDScript
func Async_wait_all(drains: Array, cancel: Cancel = null):
    return await Async.wait_all(drains, cancel).wait(cancel)
```

<br />

### `wait_all_settled(drains: Array, cancel: Cancel = null) -> Variant` (static)

`drains` で指定したすべての Async (など) の状態が Completed もしくは Canceled になるまで待機します。以下と同じです:

```GDScript
func Async_wait_all_settled(drains: Array, cancel: Cancel = null):
    return await Async.wait_all_settled(drains, cancel).wait(cancel)
```

<br />

### `wait_any(drains: Array, cancel: Cancel = null) -> Variant` (static)

`drains` で指定したどれか 1 つの Async (など) の状態が Completed になるまで待機します。以下と同じです:

```GDScript
func Async_wait_any(drains: Array, cancel: Cancel = null):
    return await Async.wait_any(drains, cancel).wait(cancel)
```

<br />

### `wait_race(drains: Array, cancel: Cancel = null) -> Variant` (static)

`drains` で指定したどれか 1 つの Async (など) の状態が Completed もしくは Canceled になるまで待機します。以下と同じです:

```GDScript
func Async_wait_race(drains: Array, cancel: Cancel = null)
    return await Async.wait_race(drains, cancel).wait(cancel)
```

<br />