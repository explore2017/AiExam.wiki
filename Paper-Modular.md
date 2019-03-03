# Paper

| 描述             | url              | 参数              | 方式   | 返回 |
| ---------------- | ---------------- | ----------------- | ------ | ---- |
|     获得指定考题   |/questions/{id}|  id              |get     |     |
|     添加考题   |/questions     | Question             |post    |      |
|     修改考题   |/questions/    |Question              |put     |      |
|     删除考题   |/questions/{id}| id                   |delect  |      |
|     获得所有考题   |/questions}|                      |get     |     |
|    新增试卷基本信息  |/parer/  |   Paper              | post   |       | 
|     删除考卷   |/parer/{id}   | id                   |delect  |      |  
| 修改考卷基本信息   |/parer/{id} |id,Paper              |put     |      |  
| 获取考卷基础信息| /paper/{id}  | id                   | get    |      |
| 获取所有考卷基础信息| /paper  |                       | get    |      |
| 根据考卷Id获取题目| /paper/details/{paperId}  |    paperId   | get    |      |
| 修改试卷题目   |/parer/details/{paperId} |paperId,paperCompose|put     |      | 
|    删除考卷题目   |/parer/details/{paperId}   | paperId       |delect  |      | 
|   自动生成试卷题目  |/parer/auto/{paperId}| paperId,questionTypeId,quantity,singeScore,subjectId,keyPoint| post   |       

