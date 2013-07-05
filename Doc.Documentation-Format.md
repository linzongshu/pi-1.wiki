## Guide for English users
* Naming conventions
  * All page names should be in Camel case
  * Page names should be started with a leading prefix, for instance ```Dev.Module Structure```
    * ```Dev.```
    * ```Tutorial.```
* **Adding A New Documentation**
  * The **documentation list** page must prefix with `Doc.` and suffix with language abbreviation, for example: Doc.Pi Documentation List.en
  * The link of documentation list page should be added in **Documentation of Different Language** section of **Pi Documentation Team** page
  * New documentation must prefix with its type, if language is not English, it need to suffix with language abbreviation
      * Module development documentation prefix with `Dev.`
      * Module development tutorial prefix with `Tutorial.`
      * Front-end development prefix with `Front.`
      * User manual prefix with `Manual.`
      * For example: Dev.Module I18n
  * New documentation title must be added to **Pi Documentation List** page, and be added following information:
      * by [***]() [ _In process_ ] _maintainer: [***]()_ 
  * If the documentation language is not English, an English version link must be added at first line of the documentation, such as
      * [English]()
  * When achieves documentation, deleting the by [***]() information, and changing the status to `For review`
* **Reviewing Documentation**
  * Adding the information by [***]() before status, and changing the status to `In review`
  * When achieves review, deleting the by [***]() information, and changing the status to `Verified`

## 中文使用者请看这里
* **添加新文档**
  * **documentation list**页必须添加`Doc.`前缀，同时添加该语言的缩写作为后缀，例如: Doc.Pi Documentation List.zh-cn
  * Documentation list页的链接要加到 **Pi Documentation Team** 页面的 **Documentation of Different Language** 项
  * 新增文档必须将其类型作为前缀，如果文档非英文，同时需要添加该语言的缩写作为后缀
      * 模块开发文档前缀为`Dev.`
      * 模块开发教程前缀为`Tutorial.`
      * 前端开发文档前缀为`Front.`
      * 用户手册前缀为`Manual.`
      * 例如：Dev.Module I18n.zh-cn
  * 新文档的文档名必须加到 **Pi Documentation List** 页，同时需要在文档名后添加如下信息:
      * by [***]() [ _进行中_ ] _维护人: [***]()_ 
  * 如果该文档不是英文，其对应的英文文档的链接需要加到文档的第一行，如
      * [English]()
  * 当完成文档，需要删除by [***]()信息，同时将状态修改为`待检查`
* **检查文档**
  * 在状态前添加by [***]()信息，并将状态修改为`检查中`
  * 当完成检查，删除by [***]()信息，并将文档状态置为`已验证`