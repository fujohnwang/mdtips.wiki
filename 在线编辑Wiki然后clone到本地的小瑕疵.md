

github wiki可以clone到本地，在github repo的基础上加.wiki.git后缀就可以了， 比如：

`git@github.com:fujohnwang/mdtips.git` -> `git@github.com:fujohnwang/mdtips.wiki.git`

但clone到本地有个问题，那就是github wiki里的图片（比如在线粘贴编辑后），它不会连带着clone到本地，而是以链接到形式放在了文档中，而文档中的链接其实也不是最终位置，而是会被github重定向到AWS到S3上。

比如地址`https://github.com/fujohnwang/mdtips/assets/451506/dd0624dd-56f4-481d-80dc-f3f6a8b117c9`实际上会重定向到`https://github-production-user-asset-6210df.s3.amazonaws.com/451506/293492478-dd0624dd-56f4-481d-80dc-f3f6a8b117c9.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20231231%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20231231T063908Z&X-Amz-Expires=300&X-Amz-Signature=1b41a543efe94f1ce6f83647471293b5bd9d1000541158a4cc4a2f30e5fa6cd5&X-Amz-SignedHeaders=host&actor_id=451506&key_id=0&repo_id=737464258`，所以，这些资源其实是无法clone到本地的。（not self contained）

其他倒是没什么大问题。尤其是，你一开始就clone到本地，所有内容起草都在本地进行的时候，以上问题其实是所有都在github上在线编辑。

如果需要，其实也可以在本地再做一道解析，将解析的图片链接拉取到本地也可以。（插入图片的链接语法是固定的：`![alt](link))`）






