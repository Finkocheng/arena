==================================================
《墨将格斗试炼场》角色形象图替换说明
==================================================

当前版本默认使用程序内手绘的漫画粗描边硬汉立绘，零外部图片依赖。
如果你后续准备好了两位角色的立绘或大招特写 PNG，按下面两步即可直接替换上线，不需要改任何游戏逻辑代码：

1. 放好透明底 PNG 图片
   请将图片放到对应角色目录下（如目录不存在请新建）：
   - 铁拳·雷诺（reno）：
     assets/fighters/reno/portrait.png   （建议尺寸 280x320 或相近竖版比例，用于选人与结算界面）
     assets/fighters/reno/super.png      （建议尺寸 640x400 或相近横版比例，用于超必杀特写滑入）
   - 钢颚·维克（vik）：
     assets/fighters/vik/portrait.png
     assets/fighters/vik/super.png

2. 在 manifest.json 中登记文件名
   打开本目录下的 manifest.json，把对应字段填上即可（只换某一张就只填那一张，未填的仍会显示程序绘制的漫画立绘）：

   {
     "reno": {
       "portrait": "portrait.png",
       "super": "super.png"
     },
     "vik": {
       "portrait": "portrait.png",
       "super": "super.png"
     }
   }

3. 同步到静态发布包（若需部署网页版）
   修改完成后，把 assets/fighters/ 整个目录同步复制到「发布包_静态网站/assets/fighters/」下即可（或重新运行一次打包脚本）。

注意事项：
- 若某角色暂未放图，请保持 manifest.json 中该字段为空对象 {}，这样游戏启动时不会产生任何 404 网络报错。
- 建议使用透明背景 PNG，立绘会自动适配裁切并叠加漫画粗边框与背景网点效果。
