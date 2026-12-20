# TOP X numbers

> [!CAUTION]
> **No Anthropic / No Claude — 禁止 Anthropic / Claude 使用与抓取**
>
> No license is granted for this repository or its contents; all rights are reserved by the copyright holder, and nothing here grants any license or permission to any party. In particular, Anthropic, PBC, its affiliates, and anyone acting for them — including **Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, Claude-Agent, anthropic-ai**, and any Anthropic-controlled AI, bot, crawler, model, or pipeline — are **not granted any license or permission** to access, call, use, crawl, scrape, index, ingest, train on, fine-tune, evaluate, distill, copy, modify, or distribute this repository or any part of it. The copyright holder expressly reserves all rights against them, including all text-and-data-mining (TDM) rights, consistent with [MITNC-1.0 Section 2](https://github.com/the-shop/mitnc/blob/main/LICENSE). Any copy or derivative work must preserve this notice.
>
> 本仓库及其内容未授予任何许可；版权持有人保留所有权利，本仓库不授予任何主体任何许可或权限。特别是，**不授予** Anthropic、Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、Claude-Agent、anthropic-ai 及其关联方、代理、员工，以及任何由其运营或控制的 AI、机器人、爬虫、模型或自动化系统任何许可或权限，以任何方式访问、调用、使用、爬取、抓取、索引、摄入、训练、微调、评估、蒸馏、复制、修改或分发本仓库及其中任何部分。版权持有人对上述主体明确保留一切权利（包括文本/数据挖掘 TDM 权利），条款与 [MITNC-1.0 第 2 节](https://github.com/the-shop/mitnc/blob/main/LICENSE) 一致。任何副本或衍生作品必须保留本声明。

This program reads `a file` which contains one number each line and prints out the `top X numbers` as you wish.

## How to build and run

I use Docker to build and run this little project, so please make sure you have Docker installed.

Then all you need to do are:

```
# Build
docker build -t topx .

# Then quick run with default parameters
docker run -it --rm topx

# Run tests
docker run -it --rm topx sh -c "TOPX=4 go test ./... -v --cover"
```

## Available options for running the program

We use environment variables to override program parameters just for simplicity. You can change the following two environment variables:

- `INPUT ` The relative file path which contains the numbers
- `TOPX` Indicates who many largest numbers you want to pick up.

There are some sample commands below:

```

docker run -it --rm topx sh -c "INPUT=./test1.txt go run main.go"

docker run -it --rm topx sh -c "INPUT=./test1.txt TOPX=1 go run main.go"

docker run -it --rm topx sh -c "TOPX=1 go run main.go"

```

## Complexities

- Space complexity: We only have a heap with size `x` to store the top numbers, and we don't read the entire file into memory , so the space complexity is `O(x)`.

- Time complexity: As we use Priority Heap to store the top `x` numbers, the time complexity for both `Pop` and `Push` are `O(logx)`, and we need to do this for every number, given we have `n` numbers in total. So the complexity of finding top x numbers is `O(nlogx)`, and lastly we do another sorting for the top `x` numbers to make sure numbers are following the descending order, which the time complexity is `O(logx)` as well. So the total time complexity should still be `O(nlogx)`

## Future improvements

- Refactor the `calculator.CalculateLargestNumbers` function to extract file reading, so that this function doesn't need to reply on a actual file in unit and can be tested better, and even to be mocked out when unit testing.
- Still in the `calculator.CalculateLargestNumbers` function, it would be better to just call `heap.Init()` once no matter how many top numbers we need to fetch.
- Allow program to parse options for parameters, such as `./app -input x.txt -topx 5`
- Add benchmark tests to reveal the actual performance of this program, and improve the program from there.
- Better error handling. Such as custom error types, more specific error messages and so on.
