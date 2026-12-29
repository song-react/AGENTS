# TypeScript 代码习惯

- 代码中的静态字符串、文案内容优先使用中文，多语言的 key 也是中文， 翻译文件中的中文 key 和 value 是一样的。
- 在作用域中，不是主要的，仅仅是临时辅助的方法、变量等命名使用下划线\_、甚至双下划线\_\_开头，比如 `({size:_size}:Props) .... const [size, setSize] = useState(_size)`, `const _XXXView = ... export const View = forwardRef<ComponentRef<typeof _View>, ViewProps>`, `const _temp = a; a = b; b = _temp`, 而不是弄一堆 `originXXX`、`backupXXX` 之类的变量，避免造成过多的主线状态、方法导致不必要的阅读理解困难。
- 除非必要，不定义过多的状态，充分利用 `undefine`(表示未知，未设定), `null`(表示没有数据，空)， 如 `useState<[]string|undefine|null>()`
- 除非性能考虑、或者超过 3 行且多余 3 处复用， 或者 5 处以上复用，应当优先內联 hook、类型、辅助方法、转发文件、工具类等。
- 优先使用 TypeScript 推断类型，而非导出类型并手动指定。
- 所有的接口的参数、数据结构、字段类型(包括是否可选undefined、null )应当明确，不可使用 any、unknow 等类型，避免在业务中去检测类型(结构、类型问题应当及时暴露，避免写大量的判断代码，避免类型问题被检测处理掩盖)。现有信息无法确定结构、类型的时候应当实测后确认。
