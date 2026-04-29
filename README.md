# 🦞 SweetPear: 本地驱动的私人 AI Telegram 助理

SweetPear 是一个极其轻量、纯 Python 编写的本地 AI 智能体中枢。它抛弃了臃肿的第三方框架，通过极简的代码实现了 **Telegram 机器人**与 **Mac 本地大语言模型 (LM Studio)** 的完美直连，并原生集成了代理穿透、双擎全网搜索与防掉线守护机制。

## ✨ 核心特性

* **🔒 100% 本地推理**：大脑完全运行在本地 LM Studio 中，数据不出本地，完美适配 Mac Apple Silicon (M系列芯片) 的统一内存架构。
* **双擎智能搜索 (Dual-Engine Search)**：
  * 🆓 **基础引擎 (DuckDuckGo)**：无限次免费调用，适合日常闲聊、通用知识、天气与国外资讯查询。
  * 💎 **氪金引擎 (Tavily)**：针对“深度搜索”指令触发，精准抓取国内政策、深度研报及复杂电商比价等。为什么选Tavily，因为它有每月1000个免费的搜索，可供应急。如果你有搜索api，直接用你的更好。这个方式提供了一个极好的思路，就是在同一个模型下，通过触发关键词，可以整合多个搜索引擎，这也是本项目的亮点之一。
* **🛡️ 终极防掉线机制**：内置 `while True` 守护循环与底层超时优化，无惧小火箭代理闪断或网络波动，实现 7x24 小时待命。
* **🧹 纯文本清洗**：自动过滤大模型输出的冗余 Markdown 符号，确保 Telegram 手机端的阅读体验清爽干净。
* **🌍 完美出海**：代码级强制绑定本地代理端口，彻底解决国内服务器无法访问 Telegram 与外网搜索引擎的问题。

---

## 📱 Step 0: Telegram 手机端配置 (获取灵魂 Token)

在开始部署代码之前，你需要先在 Telegram 上“注册”你的机器人，获取连接的钥匙。无论你用的是手机 App 还是电脑客户端，操作都一样：

1. **找到机器人之父**：在 Telegram 顶部的搜索框里，搜索 `@BotFather`（注意认准带有官方蓝色认证勾号的那个）。
2. **创建新机器人**：
   * 进入与 BotFather 的聊天，点击 `Start` 或发送 `/start`。
   * 发送指令：`/newbot`。
   * **起个昵称**：输入你的机器人的显示名字（比如：`我的赛博管家`，支持中文）。
   * **设定唯一 ID**：输入机器人的用户名，**必须以 `bot` 结尾且全网唯一**（比如：`Claw_bot`）。
3. **获取 Token 密钥**：创建成功后，BotFather 会发给你一段很长的话。找到里面红色的那一串代码（格式类似 `123456789:ABCDefghIJKlmnOPQRstUVwxyz`），点击复制它。这就是下面代码中需要的 `TELEGRAM_TOKEN`。
4. **⚠️ 激活你的机器人（极易漏掉的坑）**：点击 BotFather 消息里你刚刚创建的机器人链接（比如 `t.me/Claw_bot`），进入你自己的机器人聊天界面，**务必点击底部的 `Start` 按钮**。如果不点，你的 Mac 后台是收不到你发的消息的！

---

## 🛠️ 环境准备与依赖

1. **硬件建议**：Mac (拥有 16GB 或以上统一内存，推荐 24GB+，对模型没有要求，运行的模型大小最好是比内存的一半略小即可)。
2. **软件环境**：纯净的 **Python 3.11**。
3. **推理引擎**：已安装 **LM Studio**，并启动 Local Server (默认端口 `1234`)。
4. **网络代理**：本地已运行代理工具（如小火箭/Clash），并确认 HTTP 代理端口（本示例默认为 `1082`）。
5. **API 密钥**：
   * `TELEGRAM_TOKEN`: 刚才在 BotFather 处获取的密钥。
   * `TAVILY_API_KEY`: (可选) 用于深度搜索，在 Tavily 官网申请。

---

## 🚀 极速部署

### 1. 克隆/创建项目目录
```bash
mkdir ~/ClawBot
cd ~/ClawBot
```
### 2. 创建并激活虚拟环境
```Bash
python3.11 -m venv venv
source venv/bin/activate
```
### 3. 安装核心依赖
```Bash
pip install --upgrade pip
pip install pyTelegramBotAPI openai ddgs requests
```

---

## 💻 核心代码 (bot.py)
在项目根目录下创建 bot.py，并将以下最终版代码粘贴进去。
(注意：请将配置区中的 TOKEN 和 端口 替换为你自己的实际参数)

```Python
import telebot
from telebot import apihelper
from openai import OpenAI
from ddgs import DDGS
import requests
import time
import re

# ================= ⚙️ 核心配置区 =================
TELEGRAM_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN_HERE"
TAVILY_API_KEY = "tvly-YOUR_TAVILY_API_KEY_HERE"

# 本地代理端口 (确保能连上 Telegram 和搜索引擎)
PROXY_URL = "[http://127.0.0.1:1082](http://127.0.0.1:1082)"
apihelper.proxy = {'https': PROXY_URL, 'http': PROXY_URL}

# LM Studio 本地大脑地址
LM_STUDIO_URL = "[http://127.0.0.1:1234/v1](http://127.0.0.1:1234/v1)"
# ===============================================

print("🚀 正在唤醒系统并穿透网络环境...")

bot = telebot.TeleBot(TELEGRAM_TOKEN)
client = OpenAI(base_url=LM_STUDIO_URL, api_key="lm-studio")

def clean_markdown(text):
    """扒掉大模型回复中的 Markdown 格式符号，还原为纯文本"""
    if not text: return ""
    text = re.sub(r'\*{1,2}(.*?)\*{1,2}', r'\1', text)
    text = re.sub(r'_{1,2}(.*?)_{1,2}', r'\1', text)
    text = re.sub(r'^#+\s*', '', text, flags=re.MULTILINE)
    text = re.sub(r'`(.*?)`', r'\1', text)
    return text.strip()

def free_search(query):
    """引擎 1：DuckDuckGo 免费搜索"""
    try:
        with DDGS(proxy=PROXY_URL) as ddgs:
            results = list(ddgs.text(query, timelimit='m', max_results=3))
        if results:
            return "\n\n".join([f"【标题】: {r['title']}\n【内容】: {r['body']}" for r in results])
        return "免费引擎未能搜索到相关有效信息。"
    except Exception as e:
        return f"免费搜索引擎报错: {e}"

def premium_search(query):
    """引擎 2：Tavily 氪金深度搜索"""
    url = "[https://api.tavily.com/search](https://api.tavily.com/search)"
    # 限制 max_results=2 防止上下文爆显存
    payload = {"api_key": TAVILY_API_KEY, "query": query, "search_depth": "basic", "max_results": 2}
    try:
        resp = requests.post(url, json=payload, proxies={'https': PROXY_URL, 'http': PROXY_URL}, timeout=30).json()
        if 'results' in resp and resp['results']:
            return "\n\n".join([f"【标题】: {r['title']}\n【内容】: {r['content']}" for r in resp['results']])
        return "氪金引擎未能搜索到相关有效信息。"
    except Exception as e:
        return f"氪金引擎报错: {e}"

@bot.message_handler(func=lambda message: True)
def handle_message(message):
    user_text = message.text
    print(f"\n[收到手机指令]: {user_text}")
    
    # ------------- 🧠 智能搜索路由策略 -------------
    if "深度搜索" in user_text or "全网对比" in user_text:
        bot.reply_to(message, "💎 正在启用高级引擎进行深度数据挖掘...")
        search_context = premium_search(user_text)
        system_prompt = f"你是一个强大的 AI 助理。请结合以下高级搜索资料作答：\n\n{search_context}"
        
    elif any(kw in user_text for kw in ["搜索", "查一下", "今天", "最新", "新闻", "近日"]):
        bot.reply_to(message, "🔍 正在使用免费引擎检索最新资讯...")
        search_context = free_search(user_text)
        system_prompt = f"你是一个强大的 AI 助理。请参考以下资料作答，资料不足请用自身知识库补充：\n\n{search_context}"
        
    else:
        bot.reply_to(message, "收到，大脑正在高速运算中...")
        system_prompt = "你是一个专业、严谨的 AI 助理。请直接回答用户的问题。"

    # ------------- 📤 调用大模型并回复 -------------
    try:
        response = client.chat.completions.create(
            model="local-model",
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_text}
            ],
            temperature=0.7 # 0.1为严谨，0.7为平衡，1.0+为发散创造
        )
        pure_text = clean_markdown(response.choices[0].message.content)
        bot.reply_to(message, pure_text)
        print("[✅ 回复成功！]")
    except Exception as e:
        bot.reply_to(message, f"大脑连接失败: {str(e)}")

print("🟢 ClawBot 已成功上线！等待接收消息...")

# ------------- 🛡️ 终极防掉线守护机制 -------------
while True:
    try:
        # timeout(90) 必须大于 long_polling_timeout(60)，防止假死
        bot.polling(none_stop=True, timeout=90, long_polling_timeout=60)
    except Exception as e:
        print(f"[⚠️ 网络闪断]: 尝试重新连接... ({e})")
        time.sleep(5)
```

---

## ⚠️ 部署与运行注意事项 (必看)
为了确保 ClawBot 能够 7x24 小时稳定运行（不休眠、不爆显存、不断网），请务必检查以下设置：

### 1. Mac 服务器化设置 (防休眠)
要让 Mac 成为合格的无头服务器，请在 系统设置 -> 显示器 -> 高级 (或电源/能耗选项) 中确保：

✅ 显示器关闭时，防止自动进入睡眠：打开（最核心！保证屏幕黑了代码依然跑）。

✅ 唤醒以提供网络访问：打开（防止网卡休眠导致断网）。

✅ 断电后自动启动：打开（应对意外停电）。

⛔ 防 App Nap 杀后台：运行脚本的终端窗口绝对不要最小化！ 离开电脑时直接按 Control + Command + Q 锁屏即可，最小化会导致系统为了省电强行挂起 Python 进程。

### 2. LM Studio 性能极限榨取 (M芯片专属)
在 LM Studio 右侧边栏的 Advanced Settings 中优化：

GPU Offload (GPU 卸载)：拉到最大（如 -1 或 max），确保所有计算都在强大的 Apple GPU 上进行。

Context Length (上下文长度)：推荐设为 16384 (16K)。如果拉到 24K 以上且伴随深度搜索，极易导致 (n_keep >= n_ctx) 报错从而拒绝回答。

K/V Cache Quantization：必须开启并设为 q8_0。开启后可将长文本处理时的显存消耗直接减半，防止大模型撑爆 Mac 的统一内存。

### 3. 一键启动捷径 (Alias)
无需每次进入目录和激活环境。在终端运行 nano ~/.zshrc，在末尾添加：

```Bash
alias startbot="cd ~/ClawBot && source venv/bin/activate && python bot.py"
```
保存并执行 source ~/.zshrc。以后打开终端，只需输入 startbot 即可一键唤醒助理！
