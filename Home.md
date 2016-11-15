## 快速入门
此导文引你浏览一下一个简单的[GreenDAO例子DaoExample](https://github.com/greenrobot/greenDAO/tree/master/examples/DaoExample)。免费克隆、运行代码，或[直接在Github上查看源码](https://github.com/greenrobot/greenDAO/tree/master/examples/DaoExample/src/main/java/org/greenrobot/greendao/example)。  
DaoExample是一个简单的、用来记笔记的安卓应用。你可以通过输入一些文字来创建新笔记，也可以在已有笔记上单击来删除笔记。
### Note实体和DAO类
直接看代码：在src文件夹下你可以找到笔记实体类，[Note.java](https://github.com/greenrobot/greenDAO/blob/master/examples/DaoExample/src/main/java/org/greenrobot/greendao/example/Note.java)。它被持续保存在数据库中并包含所有笔记数据，就好比id、笔记文本和创建日期。
```Java
@Entity(indexes = {
    @Index(value = "text, date DESC", unique = true)
})
public class Note {

    @Id
    private Long id;

    @NotNull
    private String text;
    private Date date;
    ...
```

一般来说，