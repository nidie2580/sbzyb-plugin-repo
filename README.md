# SBZYB 示例插件集（索引仓库）

一个可以直接在助手「插件中心 → 从仓库安装」里填写的仓库地址：

```
nidie2580/sbzyb-plugin-repo
```

根目录的 `sbzyb-repo.json` 是索引，指向下面两个独立插件仓库。

## 包含的插件

| 插件 | 说明 | 仓库 |
|---|---|---|
| 主题工坊 | 强调色 / 深浅色 / 界面风格，带独立界面 | [sbzyb-plugin-theme](https://github.com/nidie2580/sbzyb-plugin-theme) |
| 设备信息 | 读取设备型号与系统版本，演示终端授权流程 | [sbzyb-plugin-devinfo](https://github.com/nidie2580/sbzyb-plugin-devinfo) |

## 索引格式

```json
{
  "schema": 1,
  "name": "SBZYB 示例插件集",
  "plugins": [
    {
      "id": "cn.sbzyb.plugin.theme",
      "name": "主题工坊",
      "version": "1.2.0",
      "description": "一句话说明",
      "author": "nidie2580",
      "zip": "https://example.com/dist/xxx.sbzp",
      "sha256": "64 位十六进制，可选",
      "homepage": "https://github.com/..."
    }
  ]
}
```

- `zip` 可以是相对索引文件的路径，也可以是绝对 https 地址
- `sha256` 可选；填了就会在下载后校验
- 助手只接受 https

## 自己做一个插件仓库

1. 按 [sbzyb-plugins](https://github.com/nidie2580/sbzyb-plugins) 的文档写一个插件
2. 用 `tools/pack.sh` 打包成 `.sbzp`
3. 把 zip 和 `sbzyb-repo.json` 推到一个公开仓库
4. 在助手插件中心填 `你的用户名/仓库名`

## 许可

MIT
