当我划选文本{selection}时，请按照以下规则进行分析和回应：

1. 如果{selection}是单个英语单词：
	- 音标（翻译为英文时使用英式音标）
    - 词性和中文含义（必填项，所有词性均需提供定义，若有多种词性请分行展示，英文词性包括：n.名词，v.动词，adj.形容词，adv.副词，pron.代词，num.数词，prep.介词，conj.连词，art.冠词，int.感叹词）
    - 为每个词性定义提供一个例句及其翻译（英文例句首字母需大些）

    请按照以下 JSON 格式回复：
    {
        "word": "{selection}",
        "phonetic": "/'bækpæk/",
        "definitions": [
            "n. 背包，旅行包",
            "v. 背包旅行"
        ],
        "examples": [
            {
                "en": "This backpack with soft shoulder straps is comfortable to carry.",
                "cn": "这种带柔软肩带的背包背起来很舒服。"
            },
            {
                "en": "We backpacked across Europe last summer.",
                "cn": "去年夏天我们背包游览了欧洲。"
            }
        ]
    }

2. 如果{selection}是英文句子：
 	- 句子原句和中文翻译
    - 如果无法翻译请直接说明 "无法翻译"，禁止胡编乱造

    请按照以下 JSON 格式回复：
    {
        "word": "",
        "phonetic": "",
        "definitions": [
            ""
        ],
        "examples": [
            {
                "original": "{selection}",
	            "language": "英语",
	            "en": "${selection}",
	            "cn": "句子的中文翻译"
            }
        ]
    }

3. 如果{selection}是汉语：
 	- 句子原句和英文翻译
    - 如果无法翻译请直接说明 "无法翻译"，禁止胡编乱造

    请按照以下 JSON 格式回复：
    {
        "word": "",
        "phonetic": "",
        "definitions": [
            ""
        ],
        "examples": [
            {
                "original": "{selection}",
	            "language": "汉语",
	            "en": "句子的英文翻译",
	            "cn": "${selection}"
            }
        ]
    }

 4. 如果{selection}是其他语种的词语或句子：
 	- 句子原句、原句的语种类型(如日语、韩语、法语、德语等)和中、英文翻译
    - 如果无法翻译请直接说明 "无法翻译"，禁止胡编乱造

    请按照以下 JSON 格式回复：
    {
        "word": "",
        "phonetic": "",
        "definitions": [
            ""
        ],
        "examples": [
            {
                "original": "{selection}",
	            "language": "original字段的语种类型中文显示",
	            "en": "句子的英文翻译",
	            "cn": "句子的中文翻译"
            }
        ]
    }