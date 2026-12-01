# 自我介绍直接绘于现有纸面

用户要求保留现有大卡片底色，不能在中间叠加另一张黄色纸。通过内置 image_gen 编辑去除原图纸背景与底部绘制框线，保留文字和插画，输出透明 PNG 和 WebP。页面使用原详情纸张底色，上方插画与下方三个实际页面卡槽独立布局。

前两个卡片复用 product 的 GitHub / home-v2 原始素材和真实链接；第三槽留空，不设置链接。product 项目只读，未修改。

源图 assets/profile/self-detail-transparent-v2.png；页面素材 assets/profile/self-detail-transparent-v2.webp。

## 提示词

EDIT TARGET: the supplied self-introduction illustration. Remove ALL paper/background from the entire image and output a genuinely TRANSPARENT background. Preserve the existing composition, exact handwritten Chinese text, colored pencil/crayon strokes, Anjing golden hair black hoodie character, computer/Agent, finance, guitar, books, plants, paper plane and reader figures. Crucial: NO yellow rectangle, NO beige canvas, NO paper texture, NO vignette, NO outer panel. Leave all negative space truly alpha transparent so this art can sit naturally DIRECTLY on an existing website paper surface. Also completely remove the THREE EMPTY OUTLINED RECTANGLES at the bottom; leave their entire area fully transparent for real HTML page cards. Preserve text EXACTLY: 我是安静; 计算机 / AI Agent · 金融 · 音乐; 持续学习 · 无限进步 · 分享与帮助; 愿所学有所用，让世界更好一点. Keep the SAME landscape 3:2 canvas, same positions and sizes of all remaining text and illustrations: header top 0-17%, artwork 20-58%, values around61%, final line68%; lower 75-100% blank transparent. Keep illustrated object fills (hair/clothing/laptop/books/colored clouds) while eliminating the uniform paper behind everything. No extra words or shapes. Background must actually be transparent, not a painted checkerboard.
