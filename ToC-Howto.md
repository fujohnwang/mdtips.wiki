Table of Contents
=================

* [手动](#手动)
* [自动](#自动)

介绍几种方式...

> 🔔 NOTE
> 
> ToC是Table of Contents的缩写，即内容目录。

# 手动

其实ToC就是Markdown里的List加上文档内的引用作为链接， ToC不多的情况下，可以手动搞搞

# 自动

一种是使用命令行自动生成，比如使用<https://github.com/ekalinin/github-markdown-toc>： 

```bash
# local file as input
./gh-md-toc ~/projects/Dockerfile.vim/README.md
# remote file as input 
./gh-md-toc https://github.com/ekalinin/envirius/blob/master/README.md
```

比如当前文档的ToC生成：

```
(base) LuckinJohn💫 ➜  ~ git:(master) ✗ mdtoc https://github.com/fujohnwang/mdtips/wiki/ToC-Howto

Table of Contents
=================

* [](#手动)
* [](#自动)

<!-- Created by https://github.com/ekalinin/github-markdown-toc -->
```


还有一种更直观，如果你用vscode来编写markdown，那么， 可以直接使用[Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)插件的`Markdown: Create Table of Contents`命令，使用快捷键(Ctrl/CMD-Shift-P)打开命令面板选择执行就可以了。

