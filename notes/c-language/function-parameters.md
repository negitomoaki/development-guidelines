# 関数の入力引数・出力引数・戻り値

## 1. 概要

C言語の関数では、引数や戻り値を利用して呼び出し元とデータをやり取りする。

| 用語 | 英語 | 意味 |
|---|---|---|
| 入力引数 | Input Parameter | 関数にデータを渡す |
| 出力引数 | Output Parameter | 引数を経由して結果を返す |
| 入出力引数 | Input/Output Parameter | データを読み取り、書き換える |
| 戻り値 | Return Value | returnを使用して結果を返す |

## 2. 入力引数と戻り値

```c
int32_t math_add(int32_t a, int32_t b)
{
    return a + b;
}
```

使用例：

```c
int32_t result = math_add(10, 20);

// result = 30
```

aとbは入力引数であり、計算結果はreturnによって返される。

## 3. 出力引数

ポインタを利用して、呼び出し元の変数に直接結果を書き込む。

```c
void math_add(
    int32_t a,
    int32_t b,
    int32_t* result)
{
    *result = a + b;
}
```

使用例：

```c
int32_t result = 0;

math_add(10, 20, &result);

// result = 30
```

- `&result`：変数のアドレスを取得する。
- `*result`：ポインタが指す変数にアクセスする。

アドレス自体は関数に入力するが、そのアドレスが指す変数に結果を書き込むため、出力引数と呼ばれる。

## 4. 出力引数の利用目的

複数の結果を取得する場合や、戻り値を処理の成功・失敗の通知に使用する場合に便利である。

```c
bool motor_get_data(
    float* speed,
    float* current,
    float* temperature);
```

使用例：

```c
float speed;
float current;
float temperature;

bool success = motor_get_data(
    &speed,
    &current,
    &temperature);
```

戻り値で取得の成功・失敗を確認し、出力引数で速度・電流・温度を取得する。

出力引数の値は、取得成功を確認してから使用する。

## 5. Doxygenによる表記

| タグ | 読み方 | 意味 |
|---|---|---|
| `@param[in]` | パラム・イン | 入力引数 |
| `@param[out]` | パラム・アウト | 出力引数 |
| `@param[in,out]` | パラム・インアウト | 入出力引数 |
| `@return` | リターン | 戻り値 |
| `@retval` | レットバル | 戻り値ごとの説明 |

記述例：

```c
/**
 * @brief モーターの状態を取得する。
 *
 * @param[out] speed       モーター速度
 * @param[out] current     モーター電流
 * @param[out] temperature モーター温度
 *
 * @retval true  取得成功
 * @retval false 取得失敗
 */
bool motor_get_data(
    float* speed,
    float* current,
    float* temperature);
```

Doxygenのタグは説明用であり、プログラムの動作には影響しない。

## 6. 注意事項

出力引数には、書き込み可能な有効なアドレスを渡す必要がある。

## 7. 基本方針

- 単一の結果を返す場合は、原則としてreturnを使用する。
- 複数の結果を返す場合は、出力引数や構造体の使用を検討する。
- 処理の成功・失敗と取得データを分けたい場合は、出力引数を検討する。
- 必要以上に複雑な構造にしない。