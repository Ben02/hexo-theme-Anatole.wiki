## 安装和更新主题

这里介绍两种安装和更新主题的方法。安装完成后要启用主题，请编辑 Hexo 部署目录内的 `_config.yml`, 找到 `theme:` 并把那一行改成 `theme: anatole`。

### 压缩包安装（适用于稳定版）

进入 [Release](https://github.com/Ben02/hexo-theme-Anatole/releases) 页面，下载压缩包，解压到 Hexo 部署目录下的 `/themes` 文件夹内，并把类似 `hexo-theme-Anatole` 的文件夹名改为 `anatole`。更新时步骤也相似，注意自行保留对主题的更改。

### 克隆安装（适用于测试版）

本方法可以及时跟进主题的新功能。命令行下进入 Hexo 部署目录下的 `/themes` 文件夹内，使用以下命令即可安装。

```bash
git clone https://github.com/Ben02/hexo-theme-Anatole.git themes/anatole
```

更新时使用以下命令（在 `/themes` 内）：

```bash
cd anatole
git pull
```

## 安装和配置必要插件

```bash
npm install --save hexo-renderer-jade hexo-generator-archive
```

编辑 Hexo 部署目录内的 `_config.yml`，新增以下条目（若已有类似条目请自行修改）：

```yaml
archive_generator:
  per_page: 0  # 此处指定文章归档页面的条目数，0 为无限制。
  yearly: false
  monthly: false
  daily: false
```
