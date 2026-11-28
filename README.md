# 测量公式的共享误差与临界复核

测量区间是合成闭区间。各装置可引用同一个基准误差，封签给出适用来源。cm 到 mm 的比例为 10。 error 绑定具名误差来源，ref 的每次独立读数还带自己的误差半径。sameReference 表示新封签是否沿用原校正来源。history 是旧签收记录的输入。

formulas 包含常规公式与声明冲突。samples.json 中 inputs 是初始封签，low 与 repeat 是相对起点的独立追加输入。budget 表示现场可用资源。

## 本地运行

使用 Node.js 22，无需安装依赖。查看资料清单及文件字节数：

\`\`\`sh
node inspect-inputs.mjs
\`\`\`

也可以传入一个资料目录供检查。清单入口检查 UTF-8、空文件和 JSON 外层格式。源码示例可用编辑器查看。

\`\`\`sh
npm test
\`\`\`
