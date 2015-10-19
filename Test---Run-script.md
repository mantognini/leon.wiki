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
        clang dummy.c -std=c99 -Weverything -o dummy
    end; and begin
        echo "Analyzing..."
        clang -cc1 -std=c99 -analyze dummy.c
    end; and begin
        echo "Executing..."
        ./dummy
    end; and echo "Success"; or echo "FAILURE!!! [status = $status]"
end
```