# Hyper Space · 北京四中高中部

从三拱老校门进入北京四中高中部的立体像素校园。沿林荫道去六角教室上课，到老校长室看灰瓦校舍，或穿过操场找篮球队员。校园有 11 栋建筑、4 处室外地标、6 位虚构校园角色。

![校园像素场景](public/assets/coherent/overview-sizhong.png)

本仓库由 Aloraisalone 维护，基于北京四中公开版（提交 `fac84a7`）建立。项目自有代码和原创素材采用 [MIT 许可证](LICENSE)，保留[著作权声明](NOTICE)。第三方组件的许可见[来源与许可](LICENSES.md)。

## 本地游客预览

安装 Node.js 22.13 或更高版本，然后在仓库根目录运行以下命令。

```sh
npm --prefix base ci --ignore-scripts --no-audit --no-fund
npm start
```

打开[北京四中校园](http://127.0.0.1:4294/)，选择人物，使用 WASD 或方向键移动。打开图鉴可查看全部 15 个地点。构建工具、回归测试和完整服务部署说明将分批加入。
