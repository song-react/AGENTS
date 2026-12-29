# 工程目录和代码分布、命名

- 工程业务代码在 `/app` 下面，按照 expo-router 文件路由风格写页面。
- 每一级目录名字和文件名字使用简单的小写字母和“-”符号，动态路由使用关键字和中括号如`[id]`。
- 页面目录最好与 UI 页面设计能很好的一一对应。
- 页面目录应按照路由进入下一级页面“深度优先”的树目录, 比如我的-设置-隐私，那么目录就是 `me/setting/privacy` 而非 `me/` `setting/` `privacy/` 平铺。
- 不要写 `screens`, xxxxPage 这种传统、无意义的页面名字。
- 页面公共的组件放在 `components` 下面，使用 `AbcView`、`EfgModal`，后缀是它最外层 render 返回的组件同名风格，不是公共的组件就直接写在页面所在同一个文件上方，如果页面组件较多，应当放在独立的文件夹, 切文件应当带上文件夹前缀，如 `components/home/{HomeXxxxView, HomeXxxxModal}`。
- 带有 UI 的启动组件 `XxxxBootstrap` 放 `components/bootstrap/`。
- 带有 UI，并且条件渲染子节点 `XxxxProvider` 放 `components/provider/`。
- 不带有 UI，仅仅逻辑的 hooks, 使用 `use-xxxx` 放在 `/hooks` 目录下面。
- 纯方法、常量、全局公共对象等不涉及到具体业务的放在 `/utils` 下面, 比如请求接口文件 `utils/{fetch.ts, api.ts}` 和全局数据库对象 `db.ts`, 全局缓存对象。
- 资源文件， 图片、多语言等在 `/assets` 目录下， 并且分类， 并且使用 `index.ts` 导出方便使用，如 `import {svg} from 'assets`, `source={Svg.IconThemeDark}`
