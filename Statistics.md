# PyPiWrap - Statistics

This document includes the documentation for `pypiwrap`; a simple wrapper for PyPi APIs. This file documents the `pypiwrap.apis.stats` module which is a wrapper for the **PyPi Stats API**.

## Table of Contents

- [PyPiWrap - Statistics](#pypiwrap---statistics)
  - [Table of Contents](#table-of-contents)
  - [PyPI Stats API (`pypiwrap.apis.stats`)](#pypi-stats-api-pypiwrapapisstats)
    - [TopPackage](#toppackage)
    - [Statistics](#statistics)

## PyPI Stats API (`pypiwrap.apis.stats`)

### TopPackage

> **NOTE:** This class is not meant for instantiation. It should only be used in within the `Statistics` class for accessing the data held in `TopPackage`.

`TopPackage(data: dict, module=None)`

An internal Python class that handles top packages. It is specifically created by `Statistics` for better handling of this information.

> `package_data`
>
> A dictionary containing package data for the top package.

---

> `name`, `package_name`
>
> A string containing the name of the top package.

---

> `size`, `package_size_bytes`
>
> A string containing the size of the package, in bytes.

---

> `package_size_readable`
>
> A string containing the size of the package, in SI (B, KB, MB, GB, TB, ...) format.

---

> `package_size_readable_iec`
>
> A string containing the size of the package, in IEC (B, KiB, MiB, GiB, TiB, ...) format.

### Statistics

`Statistics()`

A Python class that handles PyPi statistics.

> `json`
>
> A dictionary containing statistics.

---

> `top_packages`
>
> A dictionary containing statistics for top packages.

---

> `stats`
>
> A list containing the top packages.

---

> `stats`
>
> A list containing the top packages.

---

> `total_packages_size`, `total_size`
>
> An integer containing the total size of the packages hosted on PyPi.

---

> `total_packages_size_readable`
>
> A string containing the total size of the packages hosted on PyPi, in SI (B, KB, MB, GB, TB, ...) format.

---

> `total_packages_size_readable_iec`
>
> A string containing the total size of the packages hosted on PyPi, in IEC (B, KiB, MiB, GiB, TiB, ...) format.
