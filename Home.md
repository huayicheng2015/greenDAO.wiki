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

一般来说，一个实体是一个被持续保存在数据库中的类（e.g. 一行，一个对象）。一个实体包含映射到数据库列名的属性。

现在编译工程，比如在Android Studio中点击“Build>Make project”。这样会触发greenDAO生成DAO类，比如```NoteDao.java```，它可以帮助我们在数据库中添加笔记。
### 插入和删除笔记
要知道如何添加一些笔记，先看一下[NoteActivity](https://github.com/greenrobot/greenDAO/blob/master/examples/DaoExample/src/main/java/org/greenrobot/greendao/example/NoteActivity.java)类。首先，我们必须要准备一个针对```Note```类的DAO对象，我们可以在```onCreate()```中这样做：
```Java
// get the note DAO
DaoSession daoSession = ((App) getApplication()).getDaoSession();
noteDao = daoSession.getNoteDao();
```

当用户点击添加按钮时，方法```addNote()```就会被调用。在那里，我们创建一个新的```Note```对象并且把它传给DAOs的```insert()```方法，以便于在数据库中插入：
```Java
Note note = new Note(null, noteText, comment, new Date());
noteDao.insert(note);
Log.d("DaoExample", "Inserted new note, ID: " + note.getId());
```

注意，当我们在创建笔记时，并没有传进一个id。在这种情况下，数据库会决定这条笔记的id。DAO会在从插入返回前自动设置新的id（查看Log日志）。

删除一条笔记也是一如既往，查看```NoteClickListener```：
```Java
noteDao.deleteByKey(id);
```

如果你玩得很六的话，你可以探索```NoteDao```的其它方法，诸如```loadAll()```和```update()```。
### 设置数据库
现在你已经看过DAOs了，但是如何初始化greenDAO以及底层数据库呢？  
通常你需要先初始化一个```DaoSession```，而它是典型地只在整个App中做一次，在类[Application](https://github.com/greenrobot/greenDAO/blob/master/examples/DaoExample/src/main/java/org/greenrobot/greendao/example/App.java)中：
```Java
DevOpenHelper helper = new DevOpenHelper(this, "notes-db");
Database db = helper.getWritableDb();
daoSession = new DaoMaster(db).newSession();
```

数据库由生成的```DaoMaster```类提供的帮助类```DevOpenHelper```创建。它是给你设置数据库的```DaoMaster```中```OpenHelper```类的一个实现。而不再需要写"CREATE TABLE"语句。

activity和fragment可以通过调用```getDaoSession()```来访问所有实体的DAO，就像上面描述的插入和删除笔记。
### 扩展和添加实体
你只要简单地修改或者创建Java类并以相同方式加上注解，就可以扩展或创建新的实体。接着重新构建工程。

详情请看[Modelling entities](http://greenrobot.org/greendao/documentation/modelling-entities/)。
### 下一步
现在你已经有了一个对greenDAO的初步印象了，我想自己亲手来一遍是个不错的想法。继续看[文档](http://greenrobot.org/greendao/documentation/)，就从[介绍](https://github.com/huayicheng2015/greenDAO/wiki/%E4%BB%8B%E7%BB%8D)开始吧。

最后，如果你还没找到你想要的，请[告诉我们](http://greenrobot.org/contact-support/)。