Utilities
=========

Bit of AS3 code that can be useful from time to time.

Quick Format
------------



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