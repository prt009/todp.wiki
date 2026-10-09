Welcome to the todp wiki!

after downloading the built package, add executable perms.
```
chmod +x todp
```
to use it without `./` from current directory,
```
cp todp ~/.local/bin/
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
./todp add 1 "new task" "test description for this."
./todp done 1
./todp delete 1
</pre>

#### edit commands:
<pre>
todp edit 1 t "hellllo"
todp edit 1 d "new description"
todp edit 1 td "os viva" "chapter 3,4,6"
</pre>