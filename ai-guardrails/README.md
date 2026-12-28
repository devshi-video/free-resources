# AI Guardrails: 8 free templates

By @devshi_tech | Keyword: **GUARDRAILS**

AI को DevOps काम में use करना है, पर production safe रखना है? ये templates copy करो और अपनी team के हिसाब से बदलो।

| # | Template | कब use करें |
|---|---|---|
| 1 | [Safety checklist](./01-safety-checklist.md) | AI को किसी system से जोड़ने से पहले |
| 2 | [Who approves what](./02-who-approves-what.md) | Team के साथ rules तय करते समय |
| 3 | [Kubernetes read-only access](./03-kubernetes-read-only.yaml) | AI सिर्फ देख सके, बदल न सके |
| 4 | [AWS read-only policy](./04-aws-read-only-policy.json) | Logs और metrics पढ़ने के लिए |
| 5 | [GitHub Actions approval](./05-github-approval-workflow.yml) | Deploy से पहले इंसान approve करे |
| 6 | [Rules for your AI agent](./06-ai-agent-rules.md) | Agent के instructions में डालने के लिए |
| 7 | [AI change request](./07-ai-change-request.md) | AI का suggest किया change review करने के लिए |
| 8 | [Emergency stop plan](./08-emergency-stop-plan.md) | कुछ गलत हो, तो AI का access तुरंत बंद करने के लिए |

**Template 4 के लिए:** `REGION`, `ACCOUNT_ID` और `/my-app/dev` की जगह अपनी AWS details डालो।

## Video वाली गलती से कैसे बचें?
Video में हमने दो बातें बताईं: AI को सिर्फ देखने की permission दो, और approve आप करो। असली incident से ये चार बातें और सीखो:

| क्या हुआ | क्या करो | Template |
|---|---|---|
| AI को production का token एक file में मिल गया | Token ऐसी file में मत रखो, जिसे AI पढ़ सके | 1 |
| वो token production में delete भी कर सकता था | हर token को सिर्फ ज़रूरी access दो | 3, 4 |
| Delete से पहले किसी ने approve नहीं किया | Delete के लिए लोगों का approval ज़रूरी रखो | 2, 5 |
| Backup भी साथ में delete हो गया | Backup अलग जगह रखो, जहाँ AI delete न कर सके | 1 |

## पहले ये तीन काम करो
1. Template 1 से check करो।
2. Template 3 या 4 से read-only access दो।
3. Template 2 में लिखो कि कौन सा change कौन approve करेगा।

**ध्यान रखो:** ये शुरुआत के लिए templates हैं, security guarantee नहीं। पहले test environment में चलाओ, और office में use करने से पहले अपनी team से permission लो।
