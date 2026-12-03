{%- set all_passed = (results_table | selectattr("passed") | length) == (results_table | length) %}

{%- if all_passed %}

## ステップ {{ step_number }} - 合格 ✅

{%- else %}

## ステップ {{ step_number }} - 要確認 ❌

{%- endif %}

{%- if all_passed %}
<img src="https://octodex.github.com/images/inflatocat.png" align="right" height="150px" alt="ステップ合格を示すInflatocat" />
{%- else %}

<img src="https://octodex.github.com/images/spidertocat.png" align="right" height="100px" alt="ステップの確認が必要なことを示すSpidertocat" />
一部の確認に合格しませんでした。結果を確認して、もう一度試してください。

問題を見つけましょう！🤔
{%- endif %}

| 状態 | 内容 |
| ---- | ---- |

{%- for row in results_table %}
| {% if row.passed -%}✅ 合格{%- else -%}❌ 要確認{%- endif %} | {{ row.description }} |
{%- endfor %}

{%- if tips and tips.length %}

### ヒント

{%- for tip in tips %}

- {{ tip }}
  {%- endfor %}

{%- endif %}
