<!--

@license Apache-2.0

Copyright (c) 2026 The Stdlib Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->


<details>
  <summary>
    About stdlib...
  </summary>
  <p>We believe in a future in which the web is a preferred environment for numerical computation. To help realize this future, we've built stdlib. stdlib is a standard library, with an emphasis on numerical and scientific computation, written in JavaScript (and C) for execution in browsers and in Node.js.</p>
  <p>The library is fully decomposable, being architected in such a way that you can swap out and mix and match APIs and functionality to cater to your exact preferences and use cases.</p>
  <p>When you use stdlib, you can be absolutely certain that you are using the most thorough, rigorous, well-written, studied, documented, tested, measured, and high-quality code out there.</p>
  <p>To join us in bringing numerical computing to the web, get started by checking us out on <a href="https://github.com/stdlib-js/stdlib">GitHub</a>, and please consider <a href="https://opencollective.com/stdlib">financially supporting stdlib</a>. We greatly appreciate your continued support!</p>
</details>

# Wald

[![NPM version][npm-image]][npm-url] [![Build Status][test-image]][test-url] [![Coverage Status][coverage-image]][coverage-url] <!-- [![dependencies][dependencies-image]][dependencies-url] -->

> Wald distribution constructor.

<!-- Section to include introductory text. Make sure to keep an empty line after the intro `section` element and another before the `/section` close. -->

<section class="intro">

</section>

<!-- /.intro -->

<!-- Package usage documentation. -->

<section class="installation">

## Installation

```bash
npm install @stdlib/stats-base-dists-wald-ctor
```

Alternatively,

-   To load the package in a website via a `script` tag without installation and bundlers, use the [ES Module][es-module] available on the [`esm`][esm-url] branch (see [README][esm-readme]).
-   If you are using Deno, visit the [`deno`][deno-url] branch (see [README][deno-readme] for usage intructions).
-   For use in Observable, or in browser/node environments, use the [Universal Module Definition (UMD)][umd] build available on the [`umd`][umd-url] branch (see [README][umd-readme]).

The [branches.md][branches-url] file summarizes the available branches and displays a diagram illustrating their relationships.

To view installation and usage instructions specific to each branch build, be sure to explicitly navigate to the respective README files on each branch, as linked to above.

</section>

<section class="usage">

## Usage

```javascript
var Wald = require( '@stdlib/stats-base-dists-wald-ctor' );
```

#### Wald( \[mu, lambda] )

Returns a [Wald][wald-distribution] (inverse Gaussian) distribution object.

```javascript
var wald = new Wald();

var mu = wald.mean;
// returns 1.0
```

By default, `mu = 1.0` and `lambda = 1.0`. To create a distribution having a different `mu` (mean parameter) and `lambda` (shape parameter), provide the corresponding arguments.

```javascript
var wald = new Wald( 2.0, 4.0 );

var mu = wald.mean;
// returns 2.0
```

* * *

## wald

A [Wald][wald-distribution] distribution object has the following properties and methods...

### Writable Properties

#### wald.mu

Mean parameter of the distribution. `mu` **must** be a positive number.

```javascript
var wald = new Wald();

var mu = wald.mu;
// returns 1.0

wald.mu = 3.0;

mu = wald.mu;
// returns 3.0
```

#### wald.lambda

Shape parameter of the distribution. `lambda` **must** be a positive number.

```javascript
var wald = new Wald( 2.0, 4.0 );

var lambda = wald.lambda;
// returns 4.0

wald.lambda = 3.0;

lambda = wald.lambda;
// returns 3.0
```

* * *

### Computed Properties

#### Wald.prototype.kurtosis

Returns the [excess kurtosis][kurtosis].

```javascript
var wald = new Wald( 4.0, 12.0 );

var kurtosis = wald.kurtosis;
// returns 5.0
```

#### Wald.prototype.mean

Returns the [expected value][expected-value].

```javascript
var wald = new Wald( 4.0, 12.0 );

var mu = wald.mean;
// returns 4.0
```

#### Wald.prototype.mode

Returns the [mode][mode].

```javascript
var wald = new Wald( 4.0, 12.0 );

var mode = wald.mode;
// returns ~2.472
```

#### Wald.prototype.skewness

Returns the [skewness][skewness].

```javascript
var wald = new Wald( 4.0, 12.0 );

var skewness = wald.skewness;
// returns ~1.732
```

#### Wald.prototype.stdev

Returns the [standard deviation][standard-deviation].

```javascript
var wald = new Wald( 4.0, 12.0 );

var s = wald.stdev;
// returns ~2.309
```

#### Wald.prototype.variance

Returns the [variance][variance].

```javascript
var wald = new Wald( 4.0, 12.0 );

var s2 = wald.variance;
// returns ~5.333
```

* * *

### Methods

#### Wald.prototype.cdf( x )

Evaluates the [cumulative distribution function][cdf] (CDF).

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.cdf( 0.5 );
// returns ~0.028
```

#### Wald.prototype.logcdf( x )

Evaluates the natural logarithm of the [cumulative distribution function][cdf] (CDF).

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.logcdf( 0.5 );
// returns ~-3.574
```

#### Wald.prototype.logpdf( x )

Evaluates the natural logarithm of the [probability density function][pdf] (PDF).

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.logpdf( 0.8 );
// returns ~-0.791
```

#### Wald.prototype.mgf( t )

Evaluates the [moment-generating function][mgf] (MGF).

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.mgf( 0.01 );
// returns ~1.02
```

#### Wald.prototype.pdf( x )

Evaluates the [probability density function][pdf] (PDF).

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.pdf( 0.8 );
// returns ~0.453
```

#### Wald.prototype.quantile( p )

Evaluates the [quantile function][quantile-function] at probability `p`.

```javascript
var wald = new Wald( 2.0, 4.0 );

var y = wald.quantile( 0.5 );
// returns ~1.609

y = wald.quantile( 1.9 );
// returns NaN
```

</section>

<!-- /.usage -->

<!-- Package usage notes. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="notes">

</section>

<!-- /.notes -->

<!-- Package usage examples. -->

* * *

<section class="examples">

## Examples

<!-- eslint no-undef: "error" -->

```javascript
var Wald = require( '@stdlib/stats-base-dists-wald-ctor' );

var wald = new Wald( 2.0, 4.0 );

var mean = wald.mean;
// returns 2.0

var mode = wald.mode;
// returns 1.0

var s2 = wald.variance;
// returns 2.0

var y = wald.cdf( 0.8 );
// returns ~0.137
```

</section>

<!-- /.examples -->

<!-- Section to include cited references. If references are included, add a horizontal rule *before* the section. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="references">

</section>

<!-- /.references -->

<!-- Section for related `stdlib` packages. Do not manually edit this section, as it is automatically populated. -->

<section class="related">

</section>

<!-- /.related -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->


<section class="main-repo" >

* * *

## Notice

This package is part of [stdlib][stdlib], a standard library for JavaScript and Node.js, with an emphasis on numerical and scientific computing. The library provides a collection of robust, high performance libraries for mathematics, statistics, streams, utilities, and more.

For more information on the project, filing bug reports and feature requests, and guidance on how to develop [stdlib][stdlib], see the main project [repository][stdlib].

#### Community

[![Chat][chat-image]][chat-url]

---

## License

See [LICENSE][stdlib-license].


## Copyright

Copyright &copy; 2016-2026. The Stdlib [Authors][stdlib-authors].

</section>

<!-- /.stdlib -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="links">

[npm-image]: http://img.shields.io/npm/v/@stdlib/stats-base-dists-wald-ctor.svg
[npm-url]: https://npmjs.org/package/@stdlib/stats-base-dists-wald-ctor

[test-image]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/actions/workflows/test.yml/badge.svg?branch=main
[test-url]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/actions/workflows/test.yml?query=branch:main

[coverage-image]: https://img.shields.io/codecov/c/github/stdlib-js/stats-base-dists-wald-ctor/main.svg
[coverage-url]: https://codecov.io/github/stdlib-js/stats-base-dists-wald-ctor?branch=main

<!--

[dependencies-image]: https://img.shields.io/david/stdlib-js/stats-base-dists-wald-ctor.svg
[dependencies-url]: https://david-dm.org/stdlib-js/stats-base-dists-wald-ctor/main

-->

[chat-image]: https://img.shields.io/badge/zulip-join_chat-brightgreen.svg
[chat-url]: https://stdlib.zulipchat.com

[stdlib]: https://github.com/stdlib-js/stdlib

[stdlib-authors]: https://github.com/stdlib-js/stdlib/graphs/contributors

[umd]: https://github.com/umdjs/umd
[es-module]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

[deno-url]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/tree/deno
[deno-readme]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/blob/deno/README.md
[umd-url]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/tree/umd
[umd-readme]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/blob/umd/README.md
[esm-url]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/tree/esm
[esm-readme]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/blob/esm/README.md
[branches-url]: https://github.com/stdlib-js/stats-base-dists-wald-ctor/blob/main/branches.md

[stdlib-license]: https://raw.githubusercontent.com/stdlib-js/stats-base-dists-wald-ctor/main/LICENSE

[wald-distribution]: https://en.wikipedia.org/wiki/Inverse_Gaussian_distribution

[cdf]: https://en.wikipedia.org/wiki/Cumulative_distribution_function

[mgf]: https://en.wikipedia.org/wiki/Moment-generating_function

[pdf]: https://en.wikipedia.org/wiki/Probability_density_function

[quantile-function]: https://en.wikipedia.org/wiki/Quantile_function

[expected-value]: https://en.wikipedia.org/wiki/Expected_value

[kurtosis]: https://en.wikipedia.org/wiki/Kurtosis

[mode]: https://en.wikipedia.org/wiki/Mode_%28statistics%29

[skewness]: https://en.wikipedia.org/wiki/Skewness

[standard-deviation]: https://en.wikipedia.org/wiki/Standard_deviation

[variance]: https://en.wikipedia.org/wiki/Variance

</section>

<!-- /.links -->
