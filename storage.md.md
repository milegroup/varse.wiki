Storage
=======

The storage mechanisms for the Dace application will use the underlying file system of Android. Instead of using a SQLite database, the object schema is more similar to a hierarchical database, and for that purpose a set of files is more than enough.

Take into account that groups and activities must be kept sorted, and a database is not good for that, unless you resort to an *index* field. Also, groups and activities pertain to the experiment and are not meant to be managed outside it.

The data is arranged as a JSON dump of the fields in each object.


```
data/
    user/0
        com.devbaltasarq.dace/                  -- System provided, down to here.
            res/                                -- Pictures and files are stored here.
                media-xxxx/
                    burro_con_sombrero.jpg
                    video.mp4
            db/                                 -- Database for users, experiments and results.
                id-xxxx.exp                     -- A file containing data about an experiment.
                id-xx-usr-xx-exp-xx.res         -- A file containing data about a result.

```

