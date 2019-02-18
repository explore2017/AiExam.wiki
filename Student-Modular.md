### Student 

| 描述             | url              | 参数              | 方式   | 返回 |
| ---------------- | ---------------- | ----------------- | ------ | ---- |
| 学生登录         | /student/login   | sno,password      | post   |      |
| 管理员登录       | /manage/login    | username,password | post   |      |
| 教师登录         | /teacher/login   | username,password | post   |      |
| 考试列表         | /exam            |                   | get    |      |
| 添加考试         | /exam            | exam              | post   |      |
| 修改考试         | /exam/{id}       | id                | put    |      |
| 删除考试         | /exam/{id}       | id                | delete |      |
| 获取考试试卷信息 | /exam/paper/{id} | id                | get    |      |