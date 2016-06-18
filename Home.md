In order to work with SQLDroid, the url format have to be in:
"jdbc:sqldroid:/data/data/PACKAGE_NAME_IN_DOT/DATABASE_NAME"
Example,
"jdbc:sqldroid:/data/data/com.info.ghiny.examsystem/invigilator.db"

Exception will be thrown without the "/data/data" in front
Exception will also be thrown if package name in "com/info/ghiny/examsystem" (in slash)