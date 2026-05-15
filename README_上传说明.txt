冀北电压治理案例智能查询系统
GitHub Pages 最终静态演示版

【版本定位】
- 纯静态网页版本
- 不依赖 FastAPI 后端
- 不需要 API Key
- 适合直接上传 GitHub Pages 后生成公开链接演示
- 保留案例查询、联想输入、按需查看 SQL、诊断链、治理方案、前后对比等交互

【文件说明】
1. index.html
   - 网站首页，GitHub Pages 会默认打开它

2. .nojekyll
   - 告诉 GitHub Pages 按普通静态网站发布

【最简上传步骤】
1. 新建一个 GitHub 仓库，例如：
   voltage-governance-demo

2. 将本文件夹中的：
   - index.html
   - .nojekyll
   上传到仓库根目录

3. 进入仓库：
   Settings → Pages

4. 在 Build and deployment 中选择：
   Source: Deploy from a branch

5. Branch 选择：
   main
   文件夹选择：
   /(root)

6. 保存，等待 GitHub Pages 发布完成

7. 发布后访问链接一般为：
   https://你的GitHub用户名.github.io/仓库名/

【演示建议输入】
- 查询承德丰宁孙家沟1变台双向调压治理效果
- 查询营子区南沟六组公变串联型智能调压装置治理效果
- 查询张塔台区双向越限治理措施与成效
- 查询北关513南营南储能治理效果

【说明】
如果后续需要真实连接 DeepSeek、Gemini 或本地大模型，需要另行部署后端服务；当前版本专门用于“链接可访问、演示稳定”的简单 demo。
