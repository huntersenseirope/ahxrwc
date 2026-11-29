> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Crypto 101: the book

[![CI status](https://github.com/crypto101/book/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/crypto101/book/actions/workflows/ci.yml?branch=master)

This is the source repository for [Crypto 101][], the introductory book about cryptography by [lvh][].

[Crypto 101]: https://www.crypto101.io/
[lvh]: https://twitter.com/lvh

## License

See the [LICENSE](LICENSE) file.

## Translations

For now, Crypto 101 is available only in English, but [you can help translate it into your own language](https://github.com/crypto101/book/issues/372).

## Building

Run `make book` in the root directory of the repository to convert the source files into rendered versions of all supported formats.

### Dependencies

Because there are many dependencies, using Docker is highly recommended:

```sh
docker build -t crypto101 docker/
docker run --rm -it -v "$(realpath .)":/repo -u "$(id -u)" crypto101 ./make-lang YOUR_LANGUAGE_CODE html latexpdf epub
```

`YOUR_LANGUAGE_CODE` must be a valid [Sphinx language code](https://www.sphinx-doc.org/en/master/usage/configuration.html#confval-language), such as `en`, `fr`, `ko`, or `zh_CN`.

You can find the dependency installation procedure for [ubuntu](docker/Dockerfile.ubuntu) and [fedora](docker/Dockerfile.fedora) in their dedicated Dockerfiles.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
