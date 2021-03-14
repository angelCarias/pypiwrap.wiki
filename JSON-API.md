# PyPiWrap - Data API

This document includes the documentation for `pypiwrap`; a simple wrapper for PyPi APIs. This file documents the `pypiwrap.apis.data` module which is a wrapper for the **PyPi JSON API**.

## Table of Contents

- [PyPiWrap - Data API](#pypiwrap---data-api)
  - [Table of Contents](#table-of-contents)
  - [PyPI JSON API (`pypiwrap.apis.data`)](#pypi-json-api-pypiwrapapisdata)
    - [Exceptions](#exceptions)
      - [PackageNotFound](#packagenotfound)
      - [VersionNotFound](#versionnotfound)
    - [MainAPI](#mainapi)
    - [PackageInfo](#packageinfo)
    - [ReleaseFile](#releasefile)
    - [ReleaseInfo](#releaseinfo)

## PyPI JSON API (`pypiwrap.apis.data`)

### Exceptions

#### PackageNotFound

`PackageNotFound(package)`
Exception raised when a requested package was not found.

#### VersionNotFound

`VersionNotFound(package, version)`

Exception raised when a requested version of a package was not found.

### MainAPI

`MainAPI(package: str)`

An internal Python class that handles requests to the PyPI JSON API for use in other PyPiWrap classes.

> `json`
>
> A dictionary containing the JSON data received from the API.

---

> `package`
>
> A string containing the provided package.

---

> `req`
>
> A request to the PyPI JSON API.

---

> `url`
>
> A string containing the URL where `req` performs a request to.

### PackageInfo

`PackageInfo(package: str)`

A Python class that contains package information provided by the API.

> `requested_package`
>
> A string containing the provided package.

---

> `package_info`
>
> A dictionary containing package information.

---

> `author`
>
> A string containing the author of the package.

---

> `author_email`
>
> A string containing the contact email for the author of the package.

---

> `bugtrack_url`
>
> A string containing a bug tracking URL for the package.

---

> `classifiers`
>
> A string containing the classifiers for the package. Such classifiers are listed [here](https://pypi.org/classifiers/).

---

> `description`
>
> A string containing a description of the package.

---

> `description_content_type`
>
> A string containing the MIME type or content type of the package description.

---

> `docs_url`
>
> A string containing the documentation URL for the package.

---

> `download_url`
>
> A string containing the download URL for the package.

---

> `downloads`
>
> A dictionary containing download information.

---

> `home_page`
>
> A string containing the main URL for the package.

---

> `keywords`
>
> A string containing keywords for the package.

---

> `license`
>
> A string containing the license of the package.

---

> `maintainer`
>
> A string containing the maintainer of the package.

---

> `maintainer_email`
>
> A string containing the contact email for the maintainer of the package.

---

> `name`, `package_name`
>
> A string containing the package name.

---

> `package_url`, `project_url`
>
> A string containing the PyPi URL for the package.

---

> `platform`
>
> A string containing the platform for which the package is designed for.

---

> `project_urls`
>
> A dictionary containing the URLs for this package.

---

> `release_url`
>
> A string containing the URL for the latest release of this package.

---

> `requires_dist`, `dependencies`
>
> A list containing the dependencies for the package.

---

> `requires_python`
>
> A string containing the Python version(s) required for the package.

---

> `summary`
>
> A string containing a summary of the package.

---

> `version`, `latest_version`, `package_version`
>
> A string containing the version of the package.

---

> `available_versions`
>
> A list containing the available versions for this package.

---

> `yanked`
>
> A boolean value that indicates if the package release has been yanked.

---

> `yanked_reason`
>
> A string containing the reason of why the package was yanked, if it was.

### ReleaseFile

> **NOTE:** This class is not meant for instantiation. It should only be used in within the `ReleaseInfo` class for accessing the data held in `ReleaseFile`.

`ReleaseFile(data: dict, module=None)`

An internal Python class that handles release file information from `ReleaseInfo`. It is specifically created by `ReleaseInfo` for better handling of this information.

> `release_data`
>
> A dictionary containing data for the release file of the specified package.

---

> `comment_text`
>
> A string containing a comment regarding the release file.

---

> `digests`
>
> A dictionary containing the digests/hashes for the release file.

---

> `downloads`
>
> An integer containing the amount of downloads of the file.

---

> `filename`, `file_name`
>
> A string containing the filename of the release file.

---

> `has_sig`, `has_signatures`
>
> A boolean indicating whether the file is signed.

---

> `md5_digest`
>
> A string containing the MD5 hash/digest for the release file.

---

> `packagetype`, `package_type`
>
> A string containing the package type; either `sdist` (source distribution) or `bdist_*` (built distribution).

---

> `python_version`
>
> A string containing the Python version for which the file is designed for.

---

> `requires_python`
>
> A string containing the Python version(s) for which the file is designed for. Usually more broad than `python_version`, however may not be listed in some instances.

---

> `size`, `file_size_bytes`
>
> A string containing the size of the release file, in bytes.

---

> `file_size_readable`
>
> A string containing the size of the release file, in SI (B, KB, MB, GB, TB, ...) format.

---

> `file_size_readable_iec`
>
> A string containing the size of the release file, in IEC (B, KiB, MiB, GiB, TiB, ...) format.

---

> `upload_time`
>
> A string containing the time on which the file was uploaded, in similar to ISO format.

---

> `upload_time_iso_8601`
>
> A string containing the time on which the file was uploaded, in ISO-compliant format.

---

> `url`, `file_url`
>
> A string containing the URL on which the file is hosted.

---

> `yanked`
>
> A boolean value that indicates if the file has been yanked.

---

> `yanked_reason`
>
> A string containing the reason of why the file was yanked, if it was.

### ReleaseInfo

`ReleaseInfo(package: str, version: Union[str, list, None] = None, skip_not_found: bool = False)`

A Python class that handles release information for a package.

**Parameters**:

- **`package: str`**: The name of the package to request info for.
- **`version: Union[str, list, None] = None`**:
  - if `str`, find data for the specified release.
  - If `list`, find data for each release listed.
  - If `None`, find data for all releases.
- **`skip_not_found: bool = False`**: Determines whether to throw an exception or to skip releases that were not found. Disregarded if `version` is not a list.
  - If `False`, will throw a `VersionNotFound` exception if any of the releases were not found.
  - If `True`, will skip the releases that were not found.

**Attributes**:

> `requested_package`
>
> A string containing the package to search release(s) for

---

> `requested_version`
>
> Either a string, list, or None containing the release(s) to search for. Will search for all releases if `None`.

---

> `release_info`
>
> A dictionary containing the release information for the package.

---

> `available_versions`, `available_releases`
>
> A list containing all the releases for the package.

---

> `version_data`
>
> A dictionary containing the release files for the release(s) to search for.
