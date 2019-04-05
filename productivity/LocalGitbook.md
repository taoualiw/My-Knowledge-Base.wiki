
# Local Wiki - Gitbook

Gitbook


## How to Install ?
1. Install [Node.js](./Nodejs.md)(v4.0.0 and above is recommended), to find the directory where npm packages are installed:
  ```
  $ npm root -g
  /usr/local/lib/node_modules
  ```
2. Run the following command to install gitbook with npm
  ```
  $ npm install gitbook-cli -g
  ```
gitbook-cli is an utility to install and use multiple versions of GitBook on the same system. It will automatically install the required version of GitBook to build a book.

## How to Create a local GitBook/ Static HTML Website?

1. Create a directory with a SUMMARY.md and README.md
```
$ gitbook init ./directory
```
2. Build a static website from md directory, run the following inside the directory
```
$ gitbook build
```
==> the links would not work because the browser can not deal with file:// links, so we need a virtual host

3. Set local web server. The most prevalently used on the web is called [Apache HTTP Server](./Apache.md), commonly referred to simply as Apache.







## References
- https://github.com/GitbookIO/gitbook/blob/master/docs/setup.md
