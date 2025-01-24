| Dart              | Rust                       | Descrição                                             |
|-------------------|----------------------------|-----------------------------------------------------|
| `int`            | `i32` ou `i64`            | Para números inteiros de 32 ou 64 bits.            |
| `double`         | `f64`                     | Para números de ponto flutuante de 64 bits.        |
| `num`            | `f64` ou `i32/i64`        | Pode ser inteiro ou decimal; mapear de acordo.     |
| `bool`           | `bool`                    | Representa valores booleanos (`true` ou `false`).  |
| `String`         | `String`                  | Cadeias de caracteres UTF-8.                      |
| `List<T>`        | `Vec<T>`                  | Lista de elementos do tipo `T`.                   |
| `Map<K, V>`      | `HashMap<K, V>`           | Mapeamento de chave-valor; pode usar `BTreeMap`.   |
| `dynamic`        | `serde_json::Value`       | Tipo dinâmico ou polimórfico.                     |
| `void`           | `()`                      | Representa ausência de retorno (unit type).       |
| `Null`           | `Option<T>` (como `None`)| Representa valores nulos ou ausentes.             |
| `Future<T>`      | `std::future::Future<T>`  | Para operações assíncronas.                       |
| `Stream<T>`      | `tokio::stream::Stream<T>`| Fluxo de valores assíncronos.                     |
| `Set<T>`         | `HashSet<T>`             | Conjunto de elementos únicos do tipo `T`.         |
| `Duration`       | `std::time::Duration`     | Representa duração de tempo.                      |
| `DateTime`       | `chrono::DateTime<Utc>`   | Representa data e hora.                           |
| `Uint8List`      | `Vec<u8>`                 | Lista de bytes.                                    |
