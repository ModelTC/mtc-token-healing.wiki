# Token healing

Token healing 基本的思路就是将用户输入切分为前后缀，前缀 tokenize 并 prefill 后，在生成第一个 token 时只寻找以后缀开头的 token。

## 后缀文本与 Tokens

实际上最脏的工作主要是和 tokenizer 相关的，因为 normalizer 等过程的存在，
是没有一个很好的办法把用户输入文本和 token 序列，以及和 token 内容之间，建立双向的映射关系。
尤其是一些 tokenizer 继承了早期 NLP 相关研究的特性，硬是在文本前面加了个空格。
但好在支持 fill in the middle 的模型，暂时只见到过 BPE 的 tokenizer。
并且业务场景也通常是代码补全（非通用的文档补全），token healing 处理到的位置通常都是 ascii 可表示的字符。

初步看可以稍微做的简易一些，但 token 和原始字节串之间的映射是没办法避免了。

## 前缀 tokenization

另外，对于不同位置切割后的 tokenization，
可以暂时先考虑 CPU 并行处理。
虽然有看到一篇本科毕业论文是关于 BPE tokenizer 的 re-tokenize，
有实现，但没分析复杂度，没办法用。

## Better solution? `GreedyTokenizer`?

未来可以考虑推行之前实现的 `GreedyTokenizer`，可以 increamentally tokenize，并且还能做到可持久化，快速获取任意长度前缀的 token 序列。

### `Trainer`

现在 `GreedyTokenizer` 主要是还差一个 `Trainer` 的实现，
最好是根据 tokenize 的流程，设计一下最优压缩率的词表生成的方案。

对于 `Trainer`，
猜测直接在训练数据上建立后缀树或后缀自动机，然后按子串频率从高到低直接取出来即可。
对于在同一个状态上的子串，取最长的就行，毕竟更短的子串走到的是同一个状态，
tokenize 过程中肯定会拓展变成最长串的，因为训练时两种子串频率相同，不可能用短串作为 token 能让整体 token 序列变短。

## Models & Tokenizers

都是 BPE。

| Model | Tokenizer |
| - | - |
| CodeLlama | prefix space + space replacement + **byte fallback** |
| Qwen 2.5 Coder | NFC + **byte level** |
| CodeGemma | CodeLlama + splitting spaces and merged with previous |
| Starcoder | individualize digits + **byte level** |
| Starcoder 2 | 同 Starcoder |
| IBM Granite Code | 同 Starcoder |

对于词表和原始字节串之间，看上面的表，只需要考虑 byte fallback（`<0x77>`, ...）的形式，以及 byte level（`Ġ`, ...）。

麻烦点的就是还有 NFC 之类的 unicode normalizer，可以在做 token healing 之前把这些 normalize 做了。

另外如果真的有不好处理的，可以考虑直接把 tokenizer 改了，表现尽量相同就好。

## 复杂度

记词表内最长词为 $t$，输入文本长度为 $n$，实际最多有 $\mathcal{O}{(t)}$ 种切分方案。

但 BPE tokenize 的整体过程并不具有后效性，想过增量 tokenize 的时候，是不是 token 序列后缀的变化量有只和 $t$ 相关的上界。
但想过几种分析的方式，基本都需要引用到输入长、词表大小或字符表大小。

只能说，实际大部门模型的 BPE tokenizer 的词表基本上都会让不同的切分方案的前缀的 token 序列之间，共享有很长的一段 tokens 前缀。

当然，换成 `GreedyTokenizer` 的情况下，不共享的 tokens 序列后缀的长度总和上界显然是 $\mathcal{O}{(t^2)}$。
因为每次在被 tokenize 的文本后缀增加字符，最多会向前合并 $\mathcal{O}{(t)}$ 个 tokens，并新增 1 个 token。