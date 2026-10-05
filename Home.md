Welcome to the todop wiki!

after downloading the built package, add executable perms.
```
chmod +x todop
```
to use it without `./` from current directory,
```
cp todop ~/.local/bin/
```
after typing the name, (no hiphen `-` before args)
## commands:
<pre>
list     :to list the tasks u have.
add      :to add a new task.
          add [id] [task] [description]
edit     :to edit a task with id.
          edit [id] [td|t|d] [args..]
            td: [td] [task] [desc]  edit both title and description.
            t : [t] [task]          edit only title.
            d : [d] [desc]          edit only description.
delete   :to delete a task.
          delete [id]
done     :to mark as done.
          done [id]
</pre>

### example
<pre>
./todop add 1 "new task" "test description for this."
./todop done 1
./todop delete 1
</pre>

#### edit commands:
<pre>
todop edit 1 t "hellllo"
todop edit 1 d "new description"
todop edit 1 td "os viva" "chapter 3,4,6"
</pre>