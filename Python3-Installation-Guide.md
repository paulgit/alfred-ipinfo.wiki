Following the release of macOS 12.3, Apple has decided [not to include built-in Python](https://developer.apple.com/documentation/macos-release-notes/macos-12_3-release-notes#Python) which this workflow makes use of.

Therefore, in order to make this workflow work, you now need to install `python3` by yourselves.

To make things more smooth and more consistent, only python3 installed using homebrew is supported.

## 1. Install Homebrew

Install Homebrew following the [official guide](https://brew.sh/)

## 2. Install Python 3 with Homebrew

```shell
brew install python
```

Normally, any Python 3 should work

## Final Notes

* For the advanced users, you can manually change the python3 executable used, but I can't guarantee everything to work as expected
* Try a clean reinstall of the workflow and python if it fails. Open an issue and detail your macOS, Alfred, Python version if you still can't make it to work, and I'll see if I can help ASAP
