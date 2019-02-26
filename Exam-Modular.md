# Exam

| 描述             | url              | 参数              | 方式   | 返回 |
| ---------------- | ---------------- | ----------------- | ------ | ---- |
|     添加考试   |/exam|  name subjectId examTypeId subscribe |post|     |
|     添加考题   |/questions     |   question             |post    |      |
|     修改考题   |/questions/    |question              |put     |      |
|     删除考题   |/questions/{id}| id                |delect  |      |
|     添加考卷   |/parer/          |                   | post |      | 
|     删除考卷   |/parer/{id}       | id             |delect  |      |  
|     修改考卷   |/parer/{id}      |id               |put     |      |  
| 获取考卷信息| /paper/{id}  | id                | get    |      |