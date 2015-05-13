Comme on travaille en groupe on va juste utiliser une version light de Git Flow. Le temps est court pour expliquer le bien fonde de Git Glow mais vous pouvez le lire en detail [ici](http://nvie.com/posts/a-successful-git-branching-model/)

Dans le repo dossoagri il y a un branche master et dev.

Il fait clone la branche dev en local puis créer une branche avec votre pseudo.
Vous faites vos commits en local et lorsque c'est stable (unit test ok), vous faites un push vers remote de votre branche et vous le signaler via slack.
Ainsi celui qui faite les releases va faire le merge vers dev et deployer.
Apres les tests, dev est merged vers master. 