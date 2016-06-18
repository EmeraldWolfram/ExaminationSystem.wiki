Welcome to the ExaminationSystem wiki!Thanks for the free JDBC driver, it works great until now for my project.

BUT

I found that the Quick Start Guide of this repository actually quite misleading.
I was a beginner in JAVA and I failed many times on getting the SQLiteCantOpenDatabaseException
because the path given in the example given was "jdbc:sqldroid:/com/example/myandroid/addressbook.db" but this actually didn't work for me.

After many hours of debugging, I finally get the reason which is due to the url for connection. 
(Sorry, I was a beginner in JAVA and Android. I normally do C only ^.^)

In order to work, the url format have to be in:
"jdbc:sqldroid:/data/data/PACKAGE_NAME_IN_DOT/DATABASE_NAME"
Example,
"jdbc:sqldroid:/data/data/com.info.ghiny.examsystem/invigilator.db"

Exception will be thrown without the "/data/data" in front
Exception will also be thrown if package name in "com/info/ghiny/examsystem" (in slash)
I don't really know why.

Just a feedback for you that the Quick Start was not working.

However, nice work.