| 描述                   | url                           | 参数                                 | 方式   | 返回 |
| ---------------------- | ------------------------      | ----------------------------------- | ----   | ---- |
| 获取所有考试           | /exam                          |                                     | GET    |      |
| 通过考试id列出所有批次  | /exam/batch/{exam_id}          | exam_id                             | GET    |      |
| 考试批次报名           | /exam/batch/enroll/{batch_id}  | id                                  | GET    |      |
| 取消考试               | /exam/batch/cancel/{exam_id}   | exam_id                             | Get    |      |
| 添加考试               | /exam                          | Exam                                | post   |      |
| 添加考试批次           | /exam/batch                    | Batch                               | post   |      |
| 删除考试批次           | /exam/batch                    | Batch                               | delete |      |
| 开始考试              | /exam/start                     | Batch                               | post   |      |
| 终止考试              | /exam/end                       | Batch                               | post   |      |
| 考试信息发布           | /exam/push                     | subjectId examTypeId subscribe      | post   |      |