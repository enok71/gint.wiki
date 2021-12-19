By default `gint` is built using a standard ISO/ANSI C 1999 implementation. This makes things work without hazzle for all hardware and C compilers. However, it does not take advantage of any machine instruction extension for _carryless multiplication_. Some modern processors have such an extension which can significantly improve performance for Galois polynomial multiplication and division.

`gint` currently supports `Intel CLMUL`, `Armv7 Neon SIMD` and `Armv8 Crypto` extensions. If you have a processor with any of the supported instruction extensions and want to take advantage of it you need to set the `CFLAGS` environment variable to an appropriate value when building using `pip`.

```
Extension         | CFLAGS                    | Performance gain
====================================================
x86_64 CLMUL      | -msse4.1 -mpclmul         | x 10
armv7a Neon       | -march=armv7-a -mfpu=neon | x 2
armv8a Crypto     | -march=armv8-a+crypto     | x 5
```

The above CFLAGS values are for `gcc` C compiler. For other compiler brands the CFLAGS value may differ, consult the compiler documentation. Other values for `-march=` may be beneficial depending on processor model. If the binary only needs to work on the build machine `-march=native` on x86_64 architecture will imply the `-msse4.1` and `mpclmul` options automatically, if the processor supports them and gcc successfully detects the processors capabilities. In fact most Intel processors after 2010 and most AMD processors after 2013 supports SSE4.1 and CLMUL. On arm architectures `-march=native` often fails to enable the necessary extensions, because gcc fails to detect the processor features, so the explicit flags in the table above must be used. And - again - other compilers than gcc behave differently.

For instance, to build `gint` using `gcc` with support for `x86_64 CLMUL` on a build host with that extension run:

```
CFLAGS="-march=native" pip install --no-binary gint --force-reinstall gint
```

The `--no-binary gint` flag guarantees that `gint` is really built from sourcecode and not downloaded as a pre-built binary. The `--force-reinstall` flag ensures that the rebuild takes place even if `gint` is already installed.
