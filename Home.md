### 试卷 exam
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|user_id|int|创建人id|
|course_id|int|课程ID|
|title|String|标题|
|limit|double|及格线|
|begin_time|String|开始时间|
|end_time|String|截止时间|
|time_long|int|考试限时|
----
### 考题 exam_question
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|exam_id|int|试卷ID|
|type|int|考题类型(0-单选;1-多选;2-判断)|
|question_name|String|选项名称|
|desc|String|选项描述|
----
### 考题 exam_option
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|exam_id|int|试卷ID|
|exam_question_id|int|试题ID|
|option_name|String|选项名称|
|desc|String|选项描述|
----
### 考题答案 exam_answer
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|exam_id|int|试卷ID|
|exam_option_id|int|考题ID|
----
### 考生答卷 exam_instance
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|user_id|int|考生ID|
|exam_id|int|考卷ID|
|score|double|得分|
|begin_time|String|开始答题时间|
|submit_time|String|提交时间|
----
### 考生答案 exam_instance_answer
|字段|类型|描述|
|-|:-| -:|
|id|int|ID|
|exam_id|int|exam_id|
|exam_option_id|int|exam_option_id|
----