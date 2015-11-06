### Automatically run Leon on dummy.scala when it is rebuilt or dummy.scala is updated

```fish
fswatch (which leon) dummy.scala | while read event
    clear; clear; clear;
    begin
        echo "Running Leon..."
        rm -f dummy.c dummy
        leon --xlang --genc dummy.scala --o=dummy.c --debug=genc
    end; and test -f dummy.c; and begin 
        echo "Produced code:"
        cat dummy.c
    end; and begin
        echo "Compiling..."
        clang dummy.c -std=c99 -Weverything -g -O0 -o dummy
    end; and begin
        echo "Analyzing..."
        clang -cc1 -std=c99 -analyze dummy.c
    end; and begin
        echo "Executing..."
        ./dummy
    end; and echo "Success"; or echo "FAILURE!!! [status = $status]"
end
```

### Run Leon on all scala file in the current directory

```fish
for f in *.scala
    set b (basename -s .scala $f)
    set c $b.c
    set l $b.log
    rm -f $l
    begin
        leon --xlang --genc --debug=genc --o=$c $f; and clang -std=c99 -Weverything -g -O0 $c -o $b; and eval "./$b"
    end > $l 2>&1; and echo "$b √"; or echo "$b :-( I got $status"
end
```

Clean artifacts:
```fish
for f in *.scala
    set b (basename -s .scala $f)
    set c $b.c
    set l $b.log
    rm -rf $l $b $c $b.dSYM
end
```