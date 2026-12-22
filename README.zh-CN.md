# CSHI · 面向对话式推荐系统的用户模拟器

[English](README.md) · **简体中文** &nbsp; | &nbsp; [ACM](https://doi.org/10.1145/3696410.3714858) · [论文 PDF](https://dl.acm.org/doi/pdf/10.1145/3696410.3714858) · [arXiv](https://arxiv.org/abs/2405.08035) · [BibTeX](#引用)

[**A LLM-based Controllable, Scalable, Human-Involved User Simulator Framework for Conversational Recommender Systems**](https://doi.org/10.1145/3696410.3714858)<br>
Lixi Zhu, Xiaowen Huang, Jitao Sang · **WWW 2025**

用模拟用户评测电影推荐系统时，有个容易忽略的问题。模拟用户事先知道目标电影，如果第一句话就说出了片名，推荐系统只要重复一遍就能命中。

**CSHI**（Controllable, Scalable, Human-Involved）用大语言模型扮演用户，再通过插件控制用户能说出哪些偏好、如何回应推荐，以及什么时候会意识到自己还有别的需求。

下图中，模拟用户想找的电影是《拯救大兵瑞恩》。左侧可以看到目标电影和当前偏好，右侧的推荐系统在第一轮只得到一条线索——用户想看一部两到三小时的电影。

![左侧显示目标电影《拯救大兵瑞恩》和用户偏好，右侧对话只透露了片长要求](assets/2.png)

<details>
<summary>查看更多截图 · 会话设置、插件输出与单提示词基线</summary>

**会话设置**　在 [Streamlit 界面](src/app.py) 中选择用户、目标电影和对话模式。

![CSHI 侧栏中的用户、目标电影、模式和电影属性设置](assets/1.png)

**插件输出**　查看 `plugin3` 初始化本次会话时用到的电影属性。

![插件面板展示目标电影的属性](assets/3.png)

**单提示词基线**　对照查看[用单条提示词模拟用户](src/pages/Simple_User_Sim.py)时的开场对话。

![单提示词模拟器的提示词编辑框和首轮对话](assets/4.png)

</details>

## 离线查看一次会话的初始状态

仓库保存了一个以[《玩具总动员》为目标电影的样例](src/output/1/Toy%20Story%281995%29.json)。在仓库根目录运行以下命令即可查看，只需要 Python 3，无需 API 密钥或第三方依赖。

```bash
python3 - <<'PY'
import json
from pathlib import Path

state = json.loads(Path("src/output/1/Toy Story(1995).json").read_text(encoding="utf-8"))
print(state["real_time_preference_list"][0])
print("Known", state["known_tag_dict"])
print("Latent", state["unknown_tag_dict"])
PY
```

用户一开始就能说出自己对类型、演员和片长的要求。导演（John Lasseter）和上映年代（90 年代）则是潜在偏好。

假设系统推荐了另一部电影，理由里提到了“John Lasseter”。用户可能会拒绝这部电影，却意识到自己确实想看这位导演的作品。[插件 8](src/plugins/plugin8/plugin8.py) 会在被拒绝的推荐中查找与潜在偏好完全匹配的字符串，把命中的属性移到已知偏好中，并更新回复。这一步是按代码逻辑举的例子，样例文件只记录了对话开始前的状态。

## 一轮对话如何处理

[插件管理器](src/plugins/plugin_manager.py) 按优先级数值从小到大调用插件。各插件读写同一个[消息对象](src/plugins/message.py)，后续插件可以直接使用前面插件的处理结果。

| 阶段 | 处理逻辑 | 对应实现 |
| --- | --- | --- |
| `user_profile_init` | 读取用户历史，为个性化回答提供依据。 | [用户画像](src/plugins/plugin2/plugin2.py) |
| `real_time_preference_init` | 从目标电影提取属性，排除片名，再划分已知偏好和潜在偏好。 | [偏好初始化](src/plugins/plugin3/plugin3.py) |
| `handle_message` | 判断推荐系统是在提问、推荐电影还是闲聊。 | [意图识别](src/plugins/plugin6/plugin6.py) |
| ↳ 提问 | 优先结合用户看过的相关电影回答，找不到时依据当前偏好回答。 | [个性化回答](src/plugins/plugin5/plugin5.py) · [常规回答](src/plugins/plugin4/plugin4.py) |
| ↳ 推荐 | 检查推荐中是否出现目标片名，生成接受或拒绝的回复。拒绝时还可能发现新的偏好。 | [推荐反馈](src/plugins/plugin7/plugin7.py) · [偏好更新](src/plugins/plugin8/plugin8.py) |
| ↳ 闲聊 | 结合上下文，在回复中自然地带出一项已知偏好。 | [闲聊](src/plugins/plugin9/plugin9.py) |

[阶段配置](src/plugins/stages_config.json) 决定插件的执行顺序，[插件配置](src/plugins/plugins_config.json) 指定模型、电影属性和触发条件。要模拟新的行为，可以单独添加插件。论文还介绍了研究者如何通过编辑用户画像或直接加入对话来引导话题。

> **偏好划分**　当前的 `plugin3` 在排除片名后，把前 `k1` 个属性划为已知偏好，其余归为潜在偏好。代码读取了 `k2`，但没有用它限制潜在偏好的数量。仓库默认的 `k1 = 100` 足以覆盖配置中的全部非片名属性，因此默认配置和上面保存的样例会有不同的划分。

## 实验结果

论文在两种场景下评测推荐系统。第一种使用 **ReDial** 和 **OpenDialKG**（仅电影领域）中人工标注的历史对话。第二种根据 **MovieLens** 的历史交互构建用户画像，每次都从零开始对话。

如果剔除因目标信息泄露而成功的推荐，MovieLens 上测得的成功率会下降多少？

| 用户模拟器 | SR@10 | 排除泄露后的 SR@10 | 降幅 |
| --- | ---: | ---: | ---: |
| iEvaLM | 74.2% | 68.8% | 5.4 个百分点 |
| CSHI | 90.6% | 90.2% | 0.4 个百分点 |

数据来自[预印本第 3.2 节表 2](https://arxiv.org/pdf/2405.08035#page=6)。SR@10 表示推荐系统在十轮内成功推荐目标电影的比例。表中数字衡量的是推荐系统在不同模拟用户下的表现，不能直接用来判断模拟用户有多像真人。

## 运行研究代码

离线样例可以直接查看。从新克隆的仓库启动原版交互演示，还需要补齐数据并调整几处代码。

- **运行入口**　[Streamlit 应用](src/app.py)和[命令行示例](src/main.py)使用 [UserSimAgent](src/user_sim_agent.py)。根目录下的 [UserSimV3](user_sim_agent.py) 是另一套入口，在 `reset()` 中依次调用两个初始化阶段。
- **路径和画像**　加载器仍引用 `../Agent4CRS/plugins/` 和 `Agent4CRS.plugins`，需要与仓库的 `src/plugins/` 目录及导入路径统一。应用从 `./user_profile/<id>.json` 读取含 `test_items` 的画像，插件 5 则在按数据集划分的子目录中查找画像。[MovieLens 压缩包](src/data/moivelens-1m.zip)提供原始数据。仓库未附生成好的画像和插件 2 需要的 `exp1_user_profile.jsonl`。
- **模型和依赖**　演示使用 Streamlit、AutoGen、pandas、Tenacity 和旧版 OpenAI 接口（`openai.ChatCompletion.create`），仓库没有锁定依赖版本。[现有配置](src/config.py)会用占位符覆盖 API 密钥。运行前请改为从环境变量读取密钥，并根据模型服务调整 AutoGen 的 `OAI_CONFIG_LIST`、模型筛选条件和插件中的模型名。请勿将密钥提交到 Git。

## 引用

如果在研究中使用了 CSHI，欢迎引用这篇 [WWW 2025 论文](https://doi.org/10.1145/3696410.3714858)。

```bibtex
@inproceedings{zhu2025cshi,
  author    = {Zhu, Lixi and Huang, Xiaowen and Sang, Jitao},
  title     = {A {LLM}-based Controllable, Scalable, Human-Involved User Simulator Framework for Conversational Recommender Systems},
  booktitle = {Proceedings of the ACM on Web Conference 2025},
  series    = {WWW '25},
  year      = {2025},
  pages     = {4653--4661},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3696410.3714858},
  url       = {https://doi.org/10.1145/3696410.3714858}
}
```
