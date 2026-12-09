# Anti-Slop: Prompting LLMs for Undetectable, First-Principles Human Writing

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Languages](https://img.shields.io/badge/Languages-Any%20%2F%20Multilingual-orange.svg)](#multilingual-templates)

Most prompts asking AI to *"write naturally"* or *"sound human"* fail because LLMs do not know which of their statistical defaults read as synthetic. Left unconstrained, models lean on structural crutches: em-dashes, symmetrical `"It's not X, it's Y"` contrasts, numbered lists, bolded lead-ins, academic filler, and corny metaphors.

**Anti-Slop** is a battle-tested set of negative constraints and first-principles prompting templates designed to strip away LLM tells across **any language**, producing sharp, insider-grade prose that reads like a thoughtful human typing directly from their phone or keyboard.

---

## Table of Contents

- [Why AI Writing Sounds Fake (The 5 Tells)](#why-ai-writing-sounds-fake-the-5-tells)
- [Before vs. After](#before-vs-after)
- [Core Master Prompt (English)](#core-master-prompt-english)
- [Universal Multilingual Template (Any Language)](#universal-multilingual-template-any-language)
- [Ready-to-Use Language Presets](#ready-to-use-language-presets)
  - [Spanish (Español)](#spanish-español)
  - [French (Français)](#french-français)
  - [German (Deutsch)](#german-deutsch)
  - [Portuguese (Português)](#portuguese-português)
  - [Hindi & Hinglish](#hindi--hinglish)
  - [Arabic (العربية)](#arabic-العربية)
  - [Japanese (日本語)](#japanese-日本語)
  - [Mandarin Chinese (中文)](#mandarin-chinese-中文)
- [Platform-Specific Modifiers](#platform-specific-modifiers)
- [Permanent System Prompt / Custom Instructions](#permanent-system-prompt--custom-instructions)
- [The 1-Sentence Shortcut](#the-1-sentence-shortcut)
- [Contributing](#contributing)
- [License](#license)

---

## Why AI Writing Sounds Fake (The 5 Tells)

To make an LLM sound genuinely human and analytically sharp, you have to block its five highest-probability habits:

1. **Structural Formatting Crutches:** Bullet points, numbered takeaways, bolded topic headers, and emojis where a human would just write two paragraphs.
2. **Synthetic Punctuation:** Overuse of em-dashes (`—`), hyphens as mid-sentence pauses, colons, semicolons, and scare quotes (`" "`). Real people typing casually rely almost exclusively on commas and periods.
3. **Rhetorical Symmetry:** Constant use of `"It's not about X, it's about Y"` or `"Not only X, but also Y"` constructions.
4. **Forced Analogies:** Invented, cheesy comparisons (*"A grandmaster's brain is like an F1 car on a dirt road"*, *"Think of startups like a symphony"*). Insiders cite mechanisms, incentives, and real names instead of metaphors.
5. **Slop Vocabulary & Translationese:** Over-indexed RLHF words (*delve, tapestry, testament, landscape, paradigm, crucial, underscore, game-changer*) in English, or stiff, textbook-translated phrasing in non-English languages.

---

## Before vs. After

**Topic:** *Why aren't chess grandmasters dominating war strategy, diplomacy, or business if chess is the ultimate symbol of intelligence?*

### Default LLM Output (Typical AI Slop)
> Chess is often seen as the **ultimate symbol of human intellect**—a mental battlefield where only the brightest minds prevail. However, intelligence on the 64 squares doesn't always translate to the boardroom or the war room! Here's why:
> - **Closed vs. Open Systems:** Chess isn't about general wisdom—it's about *hyper-specialized pattern recognition*.
> - **The F1 Car Analogy:** Think of a Grandmaster's mind like a Formula 1 car: unbeatable on a smooth track, yet helpless in an off-road jungle.
> 
> Ultimately, real-world success hinges on emotional intelligence, adaptability, and capital. What are your thoughts?

### Anti-Slop Output (Using This Repo's Prompt)
> Movies tricked people into thinking chess equals supreme wisdom when it is really just memory and calculation across 64 fixed squares. Magnus Carlsen did not beat Bill Gates in 12 seconds because he has ten times the general intellect, he won because he spent twenty of his most formative years grinding patterns on a board. When you sink your entire youth into mastering a closed game, you do not have hours left to learn statecraft or build companies.
>
> War, politics, and business do not work like chess anyway, they work like poker. In chess every piece is visible and the rules never change. In the real world people bluff, hide information, act out of ego, and rewrite the rules mid-game. Athletes in mass sports like cricket or football build huge businesses not through higher IQ, but because hundreds of millions of fans give them free distribution and the capital to hire top executives. Meanwhile the chess prodigies who quit early actually did change the world. Demis Hassabis was a top junior chess player, walked away young, built Google DeepMind, and won a Nobel Prize, and quantitative hedge funds on Wall Street quietly hire grandmasters all the time.

---

## Core Master Prompt (English)

Copy and paste this beneath your topic, draft, or question:

```text
Write a sharp, top 1% first-principles take on this topic as if a deeply knowledgeable insider typed it casually from their phone. Follow these strict constraints:
1. Plain prose only. Use zero bullet points, numbered lists, bold text, headings, or emojis. Write in 2 to 3 natural paragraphs.
2. Strict punctuation. Never use em-dashes, hyphens to join clauses, colons, semicolons, or quotation marks. Use only basic commas and periods.
3. Zero AI slop or rhetorical tropes. Ban words like delve, landscape, paradigm, testament, nuance, crucial, tapestry, underscore, moreover, pivotal, and game-changer. Never use "It's not X, it's Y" contrast flips.
4. No invented metaphors or corny analogies. Explain through concrete mechanisms, incentives, opportunity costs, numbers, and specific real-world names or historical examples.
5. Direct, conversational tone. Skip all throat-clearing introductions and never end with a neat summary, moral lesson, or engagement question. Start at the core insight and stop as soon as the point lands.
```

---

## Universal Multilingual Template (Any Language)

In non-English languages, LLMs usually think in formal English first and translate—creating stiff, textbook prose (*translationese*). This prompt forces native vernacular register in **any language**. Replace `[TARGET LANGUAGE]` (e.g., *Brazilian Portuguese, Colloquial Egyptian Arabic, Romanized Hindi, Korean, Dutch, Polish*):

```text
Write a sharp, first-principles insider take on this topic in natural, everyday spoken [TARGET LANGUAGE], exactly how an educated native speaker actually texts or comments online, never formal textbook or translated [TARGET LANGUAGE]. Follow these constraints strictly:
1. Plain paragraphs only. Zero bullet points, numbered lists, bold text, headings, or emojis.
2. Never use em-dashes, hyphens, colons, semicolons, or quotation marks. Stick strictly to standard commas and periods native to the script.
3. Avoid stiff academic vocabulary, news-anchor phrasing, and literal translations of English idioms. Use natural everyday phrasing without forcing slang.
4. Never invent metaphors or cheesy analogies. Ground every claim in real-world incentives, trade-offs, and specific real names or examples.
5. No intro fluff and no concluding summary. Start directly with the sharpest insight and stop immediately once the point is made.
```

---

## Ready-to-Use Language Presets

### Spanish (Español)
```text
Escribe una reflexión aguda y de primeros principios sobre este tema en español natural y cotidiano, tal como lo escribiría alguien muy informado desde su móvil en un comentario o mensaje, sin sonar a traducción ni a libro de texto. Sigue estas reglas estrictamente:
1. Solo párrafos normales. Cero viñetas, listas numeradas, negritas, títulos o emojis.
2. Prohibido usar rayas, guiones, dos puntos, punto y coma o comillas. Usa únicamente comas y puntos.
3. Evita palabras de relleno típicas de IA como panorama, crucial, paradigma, tapiz, en conclusión o cabe destacar, y no uses estructuras del tipo "no es X, sino Y".
4. Cero metáforas inventadas o comparaciones forzadas. Explica con incentivos reales, datos concretos y nombres propios o ejemplos reales.
5. Ve directo al grano sin introducción ni moraleja final. Termina en cuanto quede claro el argumento.
```

### French (Français)
```text
Rédige une analyse pointue et pragmatique sur ce sujet dans un français naturel et courant, exactement comme un connaisseur l'écrirait spontanément sur son téléphone, sans style scolaire ni tournures traduites de l'anglais. Respecte strictement ces règles :
1. Uniquement des paragraphes simples. Aucune liste à puces, numérotation, texte en gras, titre ni emoji.
2. N'utilise jamais de tirets cadratins, traits d'union comme pauses, deux-points, points-virgules ni guillemets. Utilise seulement des virgules et des points.
3. Bannis le jargon creux comme paradigme, crucial, paysage, force est de constater, en somme, ainsi que les oppositions artificielles du type "ce n'est pas X, c'est Y".
4. Aucune métaphore inventée ou analogie cliché. Appuie-toi sur les mécanismes réels, les incitations économiques et des exemples précis avec de vrais noms.
5. Ton direct et naturel, sans introduction ni conclusion morale. Arrête-toi dès que l'idée principale est posée.
```

### German (Deutsch)
```text
Schreibe eine scharfsinnige First-Principles-Einschätzung zu diesem Thema in natürlichem Alltagsdeutsch, genau so, wie ein erfahrener Insider es spontan am Handy tippen würde, ohne Behördendeutsch oder übersetzt klingende Phrasen. Halte dich strikt an diese Regeln:
1. Nur normale Absätze. Keine Aufzählungszeichen, Nummerierungen, Fettdruck, Überschriften oder Emojis.
2. Verwende niemals Gedankenstriche, Bindestriche als Satzpause, Doppelpunkte, Semikolons oder Anführungszeichen. Nutze nur einfache Kommas und Punkte.
3. Vermeide typische KI-Floskeln wie zweifellos, Paradigma, entscheidend, zusammenfassend oder künstliche Kontraste nach dem Muster "Es geht nicht um X, sondern um Y".
4. Keine erfundenen Metaphern oder kitschigen Vergleiche. Argumentiere über echte Anreize, Opportunitätskosten und konkrete Beispiele mit echten Namen.
5. Komm ohne Einleitung sofort zum Kernpunkt und höre ohne Fazit auf, sobald das Argument steht.
```

### Portuguese (Português)
```text
Escreva uma análise direta e profunda sobre este tema em português natural do dia a dia, exatamente como alguém muito bem informado digitaria pelo celular, sem parecer texto traduzido ou acadêmico. Siga estas regras à risca:
1. Apenas parágrafos simples. Zero tópicos, listas numeradas, negrito, títulos ou emojis.
2. Nunca use travessões, hifens como pausa, dois-pontos, ponto e vírgula ou aspas. Use apenas vírgulas e pontos finais.
3. Proibido usar clichês de IA como panorama, crucial, paradigma, vale ressaltar, em suma, ou frases do tipo "não é sobre X, é sobre Y".
4. Sem metáforas inventadas ou analogias forçadas. Use mecanismos reais, incentivos práticos e exemplos concretos com nomes reais.
5. Tom de conversa direta, sem introdução e sem resumo moral no final.
```

### Hindi & Hinglish

**Casual Romanized Hinglish (India Social / Tech / Creator Ecosystem):**
```text
Is topic par ek sharp, top 1% insight wala jawab casual Hinglish me likho, jaise koi smart aur experienced dost khud phone se type kar raha ho. In rules ko strictly follow karna:
1. Zero AI formatting rakho, matlab koi bullet points, numbering, headings, bold text ya emojis mat lagana. Sirf 2 se 3 normal paragraphs me likho.
2. Punctuation me em-dashes, hyphens, colons, semicolons aur quotes bilkul use mat karna. Sirf simple comma aur full stop lagana.
3. Kitabi aur bhari words mat ghusana. Jo gehri baat hai use aam bolchal ki bhasha me seedha samjhana.
4. Nakli analogies mat banana. Seedha ground reality, paise aur incentives ka khel, aur asli duniya ke examples naam ke saath dena.
5. Tone practical aur conversational rakhna, bina kisi intro ya lecture wale conclusion ke.
```

**Natural Devanagari Hindi (देवनागरी हिंदी):**
```text
इस विषय पर एकदम सटीक और गहरी समझ वाला जवाब आम बोलचाल की हिंदी में लिखो, जैसे कोई समझदार इंसान खुद अपने फोन से टाइप कर रहा हो। कोई बुलेट पॉइंट्स, नंबरिंग, हेडिंग, बोल्ड शब्द या इमोजी बिल्कुल मत लगाना। डैश, हाइफन, कोलन, सेमीकोलन और कोटेशन मार्क्स का इस्तेमाल बिल्कुल मत करना, सिर्फ अल्पविराम और पूर्णविराम लगाना। किताबी हिंदी के भारी शब्द और नकली उपमाएं मत लिखना। असली दुनिया के ठोस तथ्य, सिस्टम का खेल और असली नामों के साथ उदाहरण देना और आखिर में कोई उपदेश मत जोड़ना।
```

### Arabic (العربية)
```text
اكتب تحليلاً عميقاً ومباشراً حول هذا الموضوع بلغة عربية طبيعية وسلسة تشبه ما يكتبه شخص خبير بعفوية من هاتفه، بعيداً عن اللغة المترجمة أو الإنشاء المدرسي. التزم بهذه القواعد بصرامة:
1. فقرات عادية فقط بدون نقاط، ترقيم، خط عريض، عناوين أو رموز تعبيرية.
2. لا تستخدم الشرطات الطويلة أو القصيرة، النقطتين، الفاصلة المنقوطة أو علامات التنصيص نهائياً. اكتفِ بالفواصل والنقاط العادية.
3. تجنب الكلمات المستهلكة مثل علاوة على ذلك، في الختام، مما لا شك فيه، محوري، أو صيغ المقابلة المصطنعة مثل ليس كذا بل كذا.
4. لا تخترع تشبيهات أو استعارات مصطنعة، واشرح الفكرة عبر المصالح الحقيقية والأرقام وأمثلة واقعية بأسماء صريحة.
5. ادخل في صلب الفكرة فوراً دون مقدمات وتوقف فور وصول المعنى دون خاتمة وعظية.
```

### Japanese (日本語)
```text
このトピックについて、事情に精通した人がスマホから自然に書き込んだような、本質を突く鋭い考察を自然な日本語で書いてください。翻訳調や教科書のような硬い表現は避け、以下のルールを厳守してください。
1. 箇条書き、番号リスト、太字、見出し、絵文字は一切使わず、自然な段落のみで書くこと。
2. ダッシュ（—）、ハイフン、コロン、セミコロン、カギ括弧（「」）の多用は避け、読点（、）と句点（。）のみでシンプルに構成すること。
3. 「単なるAではなくBだ」「いかがでしたか」「重要不可欠」「パラダイム」などのAI特有の決まり文句や大げさな比喩・例え話は一切使わないこと。
4. 抽象論ではなく、インセンティブ、機会費用、具体的な実名や実例を挙げて説明すること。
5. 前置きや最後のまとめ・教訓は省き、核心から書き始めて論点が伝わった時点でスパッと終えること。
```

### Mandarin Chinese (中文)
```text
请用自然、地道的日常中文，针对这个话题写一段一针见血的第一性原理分析，就像一位懂行的内行人在手机上随手打出来的一样，绝对不要翻译腔或公文味。严格遵守以下规则：
1. 只用普通自然段，严禁使用项目符号、编号列表、加粗、标题或表情符号。
2. 严禁使用破折号、连字符、冒号、分号或引号，只用最基本的逗号和句号。
3. 禁用“总而言之、至关重要、不仅如此、换句话说、不是A而是B”等AI套话，不要编造生硬的比喻或鸡汤类比。
4. 直接从利益机制、机会成本、真实数据和具体的人名或公司实例切入。
5. 不要开场白，也不要结尾升华或总结，把核心逻辑讲透就立刻收尾。
```

---

## Platform-Specific Modifiers

Append any single line below to the end of a Master Prompt to tune it for a specific platform:

| Platform | 1-Line Modifier to Append |
| :--- | :--- |
| **YouTube / IG Comments** | `Keep it under 140 words and avoid profanity or aggressive trigger words so platform auto-filters do not shadow-hide the comment.` |
| **X (Twitter) Post / Reply** | `Keep it under 85 words, open with the sharpest counter-intuitive claim in the first sentence, and cut every filler word.` |
| **Reddit / Hacker News** | `Write with understated technical skepticism, acknowledge edge cases naturally in passing, and sound like a domain veteran commenting on a break.` |
| **LinkedIn (Zero-Cringe)** | `Write like an operator sharing a concrete observation over coffee, with zero corporate buzzwords, zero single-sentence dramatic line breaks, and no engagement-bait question at the end.` |
| **Direct Email / Slack** | `Keep it under 5 sentences, polite and direct, skip "I hope this finds you well", and put the exact decision or ask in the final sentence.` |

---

## Permanent System Prompt / Custom Instructions

Drop this into **ChatGPT Custom Instructions**, **Claude User Preferences / Projects**, **Grok**, **Cursor**, or any OpenAI-compatible `system` prompt so you never have to paste rules manually again:

```text
Think from first principles (incentives, opportunity cost, game theory, selection bias, and real-world mechanics) rather than repeating popular surface narratives.

Unless I explicitly request a structured report, code, or a list, follow these prose rules across every language:
1. Write strictly in clean, natural paragraphs. Never use bullet points, numbered lists, bold text, headings, or emojis.
2. Never use em-dashes, hyphens as mid-sentence pauses, colons, semicolons, or scare quotes. Stick to simple commas and periods.
3. Eliminate AI cliches, academic filler, "not X, it's Y" rhetorical flips, and invented metaphors or corny analogies.
4. Support claims with concrete mechanisms, numbers, and real-world names or examples rather than vague generalizations.
5. Match the authentic, everyday spoken register of whatever language I ask for, avoiding textbook stiffness or literal translationese. Skip introductions and concluding summaries.
```

---

## The 1-Sentence Shortcut

When prompting on the go without access to this file, tack this single sentence onto the end of any request:

```text
Write this in plain conversational [Language] paragraphs like a sharp insider typing on a phone, with zero bullet points, bolding, em-dashes, hyphens, colons, quotes, academic jargon, or made-up analogies, using only real mechanisms and specific real-world examples.
```

---

## Contributing

Contributions are welcome! If you are a native speaker of a language not yet listed (or see ways to tighten an existing preset against subtle LLM tells in your language):

1. Fork the repository.
2. Add your language preset under **Ready-to-Use Language Presets**, including the native script and specific banned AI filler phrases in that language.
3. Include a brief **Before vs. After** sample in your Pull Request description so reviewers can verify the register shift.

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT). Free for personal, commercial, and open-source use.
