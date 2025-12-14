# Scaffold

> Scaffold 前端脚手架框架

## 项目脚手架

### `Vue 3 + TypeScript 5 + Vite 6 + ant-design-vue 4 + pinia 3 +  + Unocss`

- 文档地址: [script setup | Vue.js](https://vuejs.org/api/sfc-script-setup.html) + [VS Code](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)

- 浏览器插件：Volar [Use Take Over Mode instead of TS Plugin · Discussion #471 · johnsoncodehk/volar](https://github.com/johnsoncodehk/volar/discussions/471)

### `其他依赖`

- ant-design-vue：[组件总览 - Ant Design Vue](https://antdv.com/components/overview-cn)
- axios、dayjs、 lodash、 pinia

## 本机环境

node：v22.12.0 npm: 10.9.0 pnpm: 9.2.0

### `开发环境`
安装依赖：
> pnpm install

初始化配置：
> npm run init

启动开发服务器：
> npm run dev

### `生产环境`

安装依赖：
> pnpm install

构建生产代码：
> npm run build

### `首次部署注意事项`

- 确认本机环境与部署环境是否一致
- 确认对 apps 和 scripts 文件都执行 npm install 操作

## 开发规范

### `路由创建`

在 `routes.ts` 文件中添加路由，其中 `name` 参数代表了当前路由是否在左侧菜单栏中显示。meta 配置：

- `title`：即为菜单栏显示的名称，也是面包屑显示的名称
- `icon`：主要是菜单栏显示的 icon
- `breadcrumb`：主要是处理是否显示默认面包屑，如果当前页面的面包屑不使用默认，即可改成 false，然后在页面中通过 `<template #breadcrumb>` 来进行自定义面包屑处理

如下代码：前提所有页面都需要使用 page-container 公共Layout组件进行包裹

```
<template #breadcrumb>
  <a-breadcrumb class="page-container-breadcrumb">
    <a-breadcrumb-item>
      <router-link :to="`/task/${queryParams.id}`"> 任务详情 </router-link>
    </a-breadcrumb-item>
    <a-breadcrumb-item> 到访记录 </a-breadcrumb-item>
  </a-breadcrumb>
</template>
```

- `activedKey`: 默认取的当前路由进行判断，但是有些路由设计和当前路由式平级关系，需要自定义高亮的路由地址

### `接口创建`

我们使用统一的接口创建方式，为的是保证项目中接口对接的一致性。所有的接口根据模块自动添加到`services`文件夹下，当前模块的所有类型定义，也放到对应的模块文件夹下

例如：task 任务模块

- 任务接口文件：/services/task/deleteTasksById.ts
- 任务类型文件：/services/task/task.d.ts
- 任务接口文件注册：/services/apis.ts（允许前端进行命名转换）

页面或者组件中引入的时候，直接引入 `apis` 文件即可获取

### `页面创建`

`views` 做为我们页面的入口集合，根据路由来组织页面层级

例如：task 任务管理，包含有任务列表、任务详情、任务创建

### `命名规范`

1. 文件夹命名：所有的文件夹采用kebab-case，例如：`task-view`
2. 页面命名：所有的.vue文件采用kebab-case，例如：`index.vue`
3. ts文件命名：所有的.ts文件采用小驼峰命名法，例如：`useUserStore.ts`
4. 组件命名：文件名称还是使用kebab-case，组件的命名name使用大驼峰命名法，例如：`BaseFooter`

`export default defineComponent({     name: 'BaseFooter',   })`

5. 每个页面的启动文件都可以使用index.vue命名，如果页面中有自己的组件，组件需要放在`components`目录下
6. 每个页面自己内部维护css样式，如有特殊需要，也可以放在当前页面中使用`kebab-case.less`的方式命名

页面的组织管理，是为了方便未来项目维护、迭代以及升级。尽量把一个文件的行数控制在200以内，这需要在开发之前，对需求有清晰的认知和分析拆解。

### `目录结构`

使用tree命令生成目录树

```
 # Windows（需安装Chocolatey包管理器）
  choco install tree
  # macOS
  brew install tree
  # Linux
  sudo apt-get install tree
```

在项目根目录执行：

```
tree -I "node_modules|dist|.git" --dirsfirst > directoryList.md
```

参数说明：`-I`排除指定目录，`--dirsfirst`目录优先显示

### `代码校验`

项目内集成了以下几种代码校验方式

eslint 用于校验代码格式规范 commitlint 用于校验 git 提交信息规范 stylelint 用于校验 css/less 规范 prettier 代码格式化

## ESLint

ESLint 是一个代码规范和错误检查工具手动校验代码

`# 执行下面代码.能修复的会自动修复，不能修复的需要手动修改   pnpm run lint:eslint `

## CommitLint

配置 commit-lint 的配置位于项目根目录下 commitlint.config.mjs Git 提交规范

- `feat` 新功能
- `fix` 修补 bug
- `perf` 优化相关，比如提升性能、体验
- `style` 格式、样式(不影响代码运行的变动)
- `docs` 文档
- `test` 添加测试
- `refactor` 重构(即不是新增功能，也不是修改 BUG 的代码)
- `build` 编译相关的修改，对项目构建或者依赖的改动
- `ci` 持续集成修改
- `chore` 构建过程或辅助工具的变动
- `revert` 回滚到上一个版本
- `wip` 开发中
- `workflow` 工作流改进
- `types` 类型
- `release` 发布版本

如何关闭在 .husky/commit-msg 内注释以下代码即可

```
`# npx --no-install commitlint --edit "$1"` 示例
`git commit -m 'feat: add new component'`
```

## gt-cz
项目中集成了gt-cz，在使用前先运行 `git add .`或者想提交的文件
然后运行 `npm run commit` 就可以选择相应的功能按照步骤提交代码即可

## Stylelint

stylelint 用于校验项目内部 css 的风格,加上编辑器的自动修复，可以很好的统一项目内部 css 风格配置 stylelint 配置位于根目录下 stylelint.config.mjs

## Git Hook

如何跳过某一个检查

```
# 加上 --no-verify即可跳过git hook校验（--no-verify 简写为 -n）
`git commit -m "xxx" --no-verify `
```

## lint-staged

用于自动修复提交文件风格问题 lint-staged 配置位于项目 .husky 目录下 lintstaged.config.mjs

**Pull Request:**

1. 创建自己的分支: `git checkout -b feat/xxxx`
2. 提交你的修改: `git commit -am 'feat(function): add xxxxx'`
3. 推送您的分支: `git push origin feat/xxxx`
4. 提交 `pull request`

### `字体图标的使用`

项目中有很多字体图标的需求，使用字体图标的流程：

1. 在`iconfont`中找相关的字体图标，或者请设计师设计
2. 将字体图标`svg`文件添加到`iconfont`的项目中
3. 选择 `Font class` 类型，点击生成
4. 复制代码到 `update-iconfont.sh` 文件中的`BASE_URL`配置参数中
5. 执行 `npm run update:icon`,即可同步字体文件
6. 生成的文件目录在`src/assets/font`
7. 如果生成失败可能是文件没有权限，请执行 `chmod +x scripts/update-iconfont.sh

### `本地预览`

1. 执行命令 `npm run build`,生成本地的dist文件夹
2. 执行命令 `npm run preview`,启动本地预览服务
3. 如果要修改本地预览的配置请在`server.mjs`中进行修改

### `Rider编辑器代码格式`

用Rider初始化项目的时候要把建议安装的插件都按照上，任需要手动配置的插件是prettier插件，Rider编辑器默认是禁用的需要启用

1. 打开 Rider 设置
点击顶部菜单栏中的 File（或 Rider），然后选择 Settings（Windows/Linux）或 Preferences（macOS）。
2. 配置 Prettier
   在设置窗口左侧的导航栏中，找到并点击 Plugins。
   在搜索框中输入 Prettier。
导航到 Languages & Frameworks > JavaScript > Prettier。
确保 Enable Prettier 复选框已勾选。
在 Node Interpreter 中选择正确的 Node.js 解释器路径（通常会自动检测）。
在 Prettier package 中选择正确的 Prettier 包路径（通常是 node_modules/.bin/prettier）。
如果你有自定义的 Prettier 配置文件（如 .prettierrc），确保路径正确。
3. 配置保存时自动运行 Prettier
继续在设置窗口中，导航到 Tools > Actions on Save。
勾选 Reformat Code 和 Run Code Formatter。
确保 Run Prettier 也已勾选。
