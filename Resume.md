## 个人信息

- **吴健坤** / 男
- 1998.8.20 / <span id="age">24 岁<span>
- Github：https://github.com/2015wuji01
- 所在城市：上海
- 期望职位：Golang 后端
- 兴趣爱好：魔方

## 联系方式
- 电话：13870919778
- 微信：13870919778
- QQ：646792290
- 邮箱：wujiankun1998@qq.com

## 教育经历
- 本科 / 江西师范大学 软件工程专业 / 2016.9 ~ 2020.7
- 英语水平：CET4

## 专业技能
- 熟悉 Golang，懂得使用 Gin 以及 Gorm 开发 Web 应用；懂得使用 Restful API 进行接口设计；
- 熟悉 PHP，擅长使用 Laravel 框架开发 Web 应用；熟悉 composer 的使用和发布；
- ‌熟悉 Git，懂得使用 Git flow 工作流进行合作开发；
- ‌熟悉 MySQL 基本语法，能独立设计小型项目数据库；
- ‌熟悉使用 Bootstrap、Semantic 等前端框架，以及 Element UI、Vuetify 组件库；
- 熟悉 CSS，了解 Scss 的基本语法；
- 懂得利用 Nginx 搭建和部署 Web 项目；
- 了解 Vue、jQuery 的基本用法，及 npm 的基本使用；
- 了解 Linux 基本命令和 Docker 的使用；


## 工作经历
- **深圳氢空间科技有限公司**（2020.7-2021.6）   
    &nbsp;&nbsp;&nbsp;&nbsp;公司业务项目主要有 APP、微信小程序、Web 端后台管理系统三种类型。  
    <h6 style="text-align:center;margin:3px auto;padding:0;">工作职责</h6>
    
    - **编写 API：** 日常使用 Laravel 负责项目后端 API 的开发和维护，及时编写 API 文档。开发过程中会以全栈的角度尽可能方便地为前端提供接口以及数据，并在文档中详细注明。  
    - **数据库设计：** 在公司的多个项目中参与了数据库设计，并独立负责完成了其中 2 个项目的数据库表单设计工作。
    - **后端模板升级：** 将公司的开发模板版本从 `Laravel 5.5 LTS` 提升至 `Laravel 6.x LTS`，并附加了项目模板的使用文档和设计思路。模板引用了其他开源拓展包，并在文档内汇总标注了各拓展包的 GitHub 链接以及文档链接。自模板初步完成后，已有 6 个项目投入使用，并继续由我不断迭代维护。（升级模板是我的提议，非常感谢上级能信任我，给予我发挥的机会！）  

    <h6 style="text-align:center;margin:3px auto;padding:0;">工作经历</h6>

    - **电商 SKU 设计优化：** 有项目迭代需要加入商城功能，其中后台管理系统复用了另一个项目的商城模块。在后台修改商品 sku 属性时，由前端生成 sku 笛卡尔积，但是一旦提交便会删掉商品原有的 sku 所有组合，导致 sku 商品关联失效。也就是说，可能会出现用户购物车里的商品失效，但同属性商品确实存在的情况，因为两者的 ID 已经不同。对此我觉得不合理，花了点时间设计了动态 sku 方案，由前端获取商品 sku 列表，对商品追加 sku 属性时不影响原有商品 ID 变化，缺点是后台添加商品时需要对每个商品的 sku 进行核对。但由于时间关系，该方案并没有被采纳。

## 其他项目作品
1. [**laravel-identicon**](https://github.com/2015wuji01/laravel-identicon)<span style="float:right;">https://github.com/2015wuji01/laravel-identicon</span>  
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;根据字符串生成唯一的 5x5 像素图片（类似 Github 新用户的默认头像），由另一个开源 PHP 项目 [yzalis/identicon](https://github.com/yzalis/Identicon) 移植而来。
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在使用的过程中发现了图像偏移的 bug，生成的图片存在一个像素点偏移，在图片分辨率级低的情况下偏移会十分明显。源项目无法生成带边距的图像，在看到有增加边距 issue 的情况下，完成了该 issue 并修复了上述图像偏移的 bug，提交了 PR。
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;原项目长时间未维护，提交的 PR 也一直未合并。为了方便在 Laravel 框架中使用，最终选择移植原项目，改写了项目结构，发布了 composer 包。
    
## 职业规划与自我评价
**上一家公司对我的影响：** 毕业后入职的第一家公司是外包小公司，是一个人数不到 20 人的小团队。虽然是外包公司，但在那里也收获了不少实战经验，了解了项目从无到有的过程，这些对我来说都是不可或缺的宝贵经验。在这里工作了一年，让我明白了在团队合作中，最基本也是最重要的是 **沟通**，与同事和上下级的有效沟通能避免许多问题。

**职业规划：** 现有的技术栈以后端（Golang 和 PHP）为主，也会在业余的时候研究一下前端，想试一试自己独立完成一个 web 项目。我从大学时期开始就着迷 web 开发，学习了上手非常快的 PHP，毕业后也找了一份与 PHP 和 web 相关的工作，非常满足，也非常开心。但是渐渐地就觉得 PHP 虽然开发快速，但在性能方面有着不小的瓶颈。后来我接触到 Golang，发现用 Golang 做 HTTP 服务器的话比 PHP 快很多。在确定了 Golang 是我的理想语言后，于是决定转向 Golang，短期目标仍然是 Go 以及 web 领域，有时间多再去研究一些其他的领域，比如分布式微服务，或者游戏服务器什么的。

**自我评价：** 感觉自己是一个有点完美主义的人，做产品比较抠细节，考虑比较多，但会容易导致在细枝末节的地方上浪费时间（这算一个缺点）。有时候会和朋友产生共鸣，冒出一些的奇奇怪怪的想法，可行的话会去尝试把它做出来（比如查询游戏信息用的 QQ 机器人）。做产品优先考虑的是安全和用户体验，觉得产品质量非常重要（追求极致性能也是我放弃 PHP 的原因之一吧🙈）。


<script>
var now = new Date();
var age = now.getFullYear()-1998;
document.getElementById("age").innerHTML = age + ' 岁'
</script>