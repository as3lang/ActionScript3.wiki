Utilities
=========

Bit of AS3 code that can be useful from time to time.

Quick Format
------------

```actionscript
function fastformat( pattern:String , ...args:Array ):String
{
    if( (pattern == null) || (pattern == "") ) { return ""; }
    
    var len:int = args.length;
    if( (len == 1) && (args[0] is Array) )
    {
        args = args[0];
        len  = args.length;
    }
        
    for( var i:int=0; i < len; i++ )
    {
        pattern = pattern.replace( new RegExp( "\\{"+i+"\\}", "g" ), args[i] );
    }

    return pattern;
}
```

usage
```actionscript
trace( fastformat( "hello {0}", "world" ) );
```


Stack Trace
-----------

```actionscript
function getStackTraceAt():String
{
    try
    {
        throw new Error();
    }
    catch( e:Error )
    {
        return e.getStackTrace();
    }

    return null;
}
```

usage
```actionscript
trace( getStackTraceAt() );
```


Reference
---------

see
  - [Jakcson Dunstan Archive for category AS3](http://jacksondunstan.com/articles/category/as3)
  - [Code Twiddling](http://guihaire.com/code/)
  - etc.