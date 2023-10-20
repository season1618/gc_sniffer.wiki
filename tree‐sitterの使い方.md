## tree-sitterの準備
tree-sitterはRust製パーサジェネレータだが、主要な言語については文法ファイルを定義した上で公式がパーサを用意している。例えばJavaならtree-sitter-javaリポジトリのgrammer.jsに文法が定義されている。

- https://tree-sitter.github.io/tree-sitter/
- https://crates.io/crates/tree-sitter
- https://github.com/tree-sitter/tree-sitter
- https://github.com/tree-sitter/tree-sitter-java/

Rustから利用する場合は以下のようにする。まずプロジェクトディレクトリ直下に`tree-sitter/`と`tree-sitter-java/`を置く。`tree-sitter/`で`make`を実行し実行ファイルを生成する。次に`Cargo.toml`で

```
[build-dependencies]
cc = "1.0"
```

とした上でビルドスクリプトから`tree-sitter-java/src/`以下のCファイルをコンパイルする。

```rust
extern crate cc;

use std::path::PathBuf;

fn main(){
    let dir: PathBuf = ["tree-sitter-java", "src"].iter().collect();

    cc::Build::new()
        .include(&dir)
        .file(dir.join("parser.c"))
        .compile("tree-sitter-java");
}
```

あとはFFIでC言語を呼び出す。

## tree-sitterの利用
`Parser::parse(&mut self, text: impl AsRef<[u8]>, old_tree: Option<&Tree>)`は`Option<Tree>`を返すが、`Tree`からは直接情報を取れないので、`Node`や`TreeCursor`を使うぽい。ドキュメントによると木を再帰的に走査する際は`TreeCursor`の方が効率的らしい。`Node`はソースコードの情報を直接持っていないようで、テキストを取得する際は`utf8_text<'a>(&self, source: &'a [u8])`などの関数にソースを渡す必要がある。

- https://docs.rs/tree-sitter/latest/tree_sitter/