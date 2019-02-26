| 描述                   | url                      | 参数                                 | 方式 | 返回 |
| ---------------------- | ------------------------ | ----------------------------------- | ---- | ---- |
| 获取所有考试           | /exam                     |                                     | GET  |      |
| 通过考试id列出所有批次 | /batch/{exam_id}           | exam_id                             | GET  |      |
| 考试批次报名           | /batch/enroll/{batch_id}  | id                                  | GET  |      |
| 取消考试               | /batch/cancel/{exam_id}   | exam_id                             | GET  |      |
| 添加考试               | /exam                     | Exam                                | post |      |
| 添加考试批次           | /batch/{batch}            | batch                               | post |      |
| 考试信息发布           | /exam/push                | subjectId examTypeId subscribe      | post |      |