Dockerイメージリポジトリ：[quay.io/rust-lang-ja/circleci][image-repo]

[image-repo]: https://quay.io/repository/rust-lang-ja/circleci

**イメージのタグとインストールされているソフトウェアのバージョン**

| イメージのタグ | Rust | Bookビルダー | mdbook-transcheck |
|:--|:--|:--|:--|
| rbe-mdbook-0.4.5               | v1.49.0 | mdBook v0.4.5改 | v0.2.5 |
| rust-by-example-mdbook-0.3.7-1 | v1.45.2 | mdBook v0.3.7   | v0.2.5 |
| rust-by-example-mdbook-0.3.7   | v1.45.2 | mdBook v0.3.7   | v0.2.4 |
| rust-by-example-mdbook-0.3.6   | v1.42.0 | mdBook v0.3.6   | なし |
| rust-by-example-mdbook-0.3.5   | v1.41.0 | mdBook v0.3.5   | なし |
| rust-by-example-gitbook        | v1.11.0 | なし*1 | なし |

*1: gitbook DockerイメージにはNode.js v4.2.6がインストールされており、Bookのビルド時にgitbook v1.5.0がインストールされる。
