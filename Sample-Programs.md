Here are some sample programs written in Semantax.
Note that everything about the language is currently subject to change, and
this wiki may become outdated. It is correct as of 2021-11-12.

### Hello world:
```
main module HelloWorld uses std {
    print "Hello world!";
}
```

### Stream module:
```
module std.Stream
uses
    std.Optional
{
    type Stream = record(T: type)(
        next: func{ -> Optional(T) }
    );
    
    
    $for each in stream fun$
    (T: type)
    (stream: Stream(T), fun: func{T}) {
        Optional(T) val = None;
        
        loop { val = stream.next() }
        while { val is present }
        do { fun(value of val); }; 
    }
    
    
    $stream1 + stream2$
    (T: type)
    (stream1: Stream(T), stream2: Stream(T)) -> Stream(T) {
        enum(Stream1, Stream2) currStream = Stream1;
        
        return (
            next: {
                Optional(T) val = None;
                if currStream is Stream1 {
                    val = stream1.next();
                    if val is empty {
                        currStream = Stream2;
                    };
                };
                if currStream is Stream2 {
                    val = stream2.next();
                };
                return val;
            }
        );
    }
    
    $zip stream1 and stream2 with fun$
    (T: type, S: type, R: type)
    (stream1: Stream(T), stream2: Stream(S), fun: func{(T, S) -> R}) -> Stream(R) {
        (
            next: {
                let val1 = stream1.next();
                let val2 = stream2.next();
                
                return if val1 is present and val2 is present then {
                    fun(val1, val2) 
                }
                else {
                    None
                };
            }
        )
    }
    
    $stream1 * stream2$
    $zip stream1 and stream2$
    (T: type, S: type)
    (stream1: Stream(T), stream2: Stream(S)) -> Stream(tuple(T, S) {
        zip stream1 and stream2 with (v1: T, v2: S) { (v1, v2) }
    }
    
}
```

### Lazy module:
```
module std.Lazy
uses
    std.Optional
{
    type Lazy = record(T: type)(
        value: Optional(T),
        supplier: func{->T}
    );
    
    $value of lazy$
    (T: type)
    (lazy: Lazy(T)) -> T {
        match lazy.value with (
            (value: T) { value },
            (value: NoneType) {
                lazy.value = lazy.supplier();
                return lazy.value;
            }
        )    
    }
    
    $supplier as Lazy$
    (T: type)
    (supplier: func{ -> T}) -> Lazy(T) {
        (value: None, supplier: supplier)   
    }
}
```

### Awk module:
```
module Awk
uses
    std.types.Predicate,
    std.Lazy
{    
    type Line = record(
        line: string,
        fields: Lazy(array(string))
    );
    
    $line[i]$
    (line: Line, i: int) -> string {
        if i == 0 then {
            line.line
        }
        else {
            (value of line.fields)[i-1]
        }
    }
    
    type FileIndicator = union(array(string), string);
    
    
    type PredCommand = record(
        pred: Predicate(string),
        command: func{ Line }
    );
    
    type BeginCommand = record(
        BeginCommand: NoneType, --- used as nominol tag
        command: func{}
    );
    
    type EndCommand = record(
        EndCommand: NoneType,
        command: func{}
    );
    
    type Command = union(PredCommand, BeginCommand, EndCommand);
    
    
    $stream lines from files$
    (files: FileIndicator) -> Stream(Line) {
        
    }
    
    
    
    $pred fun$
    (pred: Predicate(string), fun: func{Line}) -> PredCommand {
        (pred: pred, command: fun)
    }
    
    $BEGIN fun$
    (fun: func{}) -> BeginCommand {
        (BeginCommand: None, command: fun)
    }
    
    $END fun$
    (fun: func{}) -> EndCommand {
        (EndCommand: None, command: fun)
    }
    
    
    $awk commands files$
    (commands: array(Command), files: FileIndicator) {
        
        --- Execute any BEGIN commands
        for each in commands (command: Command) {
            match command with (
                (BeginCommand: command) { command.command() },
                (default: rest) {}
            );
        };
        
        for each in (stream lines from files) (line: Line) {
            for each in commands (command: Command) {
                match command with (
                    (PredCommand: command) {
                        if command.pred(line.line) {
                            command.command(line);
                        };
                    },
                    (default: rest) {}
                );
            };
        };
        
        --- Execute any END commands
        for each in commands (command: Command) {
            match command with (
                (EndCommand: command) { command.command() },
                (default: rest) {}
            );
        };
    }


}
```
Note the `default` syntax in matches is highly experimental. Here it stands for
all parts of the union that haven't been accounted for. I'm not sure how this would
be implemented yet.

### Awk module usage
```
main module LogReport uses Awk {
    
    --- Given a log file with the format
    --- <requestid> [<level] <message>
    --- find each request where the string 'oops' appears
    
    awk [
        /'oops'/ (line: Line) {
            print line[1];
        },
    ] argv[1:];
    
    --- the above program could be piped into sort and unique,
    --- or to impliment the whole thing in "awk":
    
    let requests be a new Set of string;
    
    awk [
        /'oops'/ (line: Line) {
            print line[1];
        },
    ] argv[1:];
    
    for each in requests (request: string) { print request };
            
}
```