# Pretty Print

Display objects in an easy to read way. 

No more scrolling for half a mile to try to read what a dictionary is, or a dataset, or a list. 

Or use it to remind yourself what the arguments to a function are. 

Or inspect what the properties of a Java class are.


# Quickstart

Install so all REPL output is pretty printed by default:
```python
>>> from shared.tools.pretty import p, pdir, install; install()
>>> p
p(o, indent='  ', listLimit=42, ellipsisLimit=80, nestedListLimit=10, directPrint=True)

>>> pdir
pdir(o, indent='  ', ellipsisLimit=120, includeDocs=False, skipPrivate=True, recurseSkips=set([]), recursePrettily=False, directPrint=True)

>>> p({'a': [1,2,{'qwer': 'zxcv'}]})
<'dict'> of 1 elements
    a : <'list'> of 3 elements
         0   |    1
         1   |    2
        {2}  |  <'dict'> of 1 elements
                   qwer : 'zxcv'
```

![image](https://user-images.githubusercontent.com/11398106/181416331-e7f1ac83-1c45-4076-a957-c74e3e4a3396.png)

# `p`

The pretty printer - format stuff in a more easily read way. Because this is often run in the Script Console, this is designed to lay out things to minimize horizontal scrolling (if possible).

```python
>>> from shared.tools.pretty import p
>>> p({'asdf': 1234, 'qwer': ['z','x',45.6]})
<'dict'> of 2 elements
    asdf : 1234
    qwer : <'list'> of 3 elements
            0   |    'z' 
            1   |    'x' 
            2   |    45.6
```


# `pdir`

Like `dir`, but prettier!

```python
>>> from shared.tools.pretty import pdir
>>> pdir(shared.tools.examples.simpleDataset)
  Properties of <com.inductiveautomation.ignition.common.BasicDataset>
  ======================================================================
  Dataset [3R ⅹ 3C]
  ----------------------------------------------------------------------
  The most base type

  Attribute                 (P)   Repr                                                                                                                          <Type>                    
  --------------------      ---   ------------------------------------------------------------------------------------------------------------------------      -----------------------   
  asXML                           H4sIAAAAAAAAALOxr8jNUShLLSrOzM+zVTLUM1BSSM1Lzk/JzEu3VQoNcdO1ULK34+WySSm2s0nO                                                                            
                                 z7GzSbEztNFPAdEmUNocTOuDZaFKjKBSplDaAlOJMVTKDEpbIinRB9oGAKHjbYmaAAAA
  binarySearch                    λ(<int>, <java.lang.Object>)                                                                                                  instancemethod           
  bulkQualityCodes                None                                                                                                                          NoneType                  
  class                                                                                                                                                                                   
  columnContainsNulls             λ(<int>)                                                                                                                      instancemethod           
  columnCount                     3                                                                                                                             int                       
  columnNames                     [a, b, c]                                                                                                                     java.util.Collections     
  columnTypes                     [class java.lang.Integer, class java.lang.Integer, class java.lang.Integer]                                                   java.util.Collections     
  data                            array([Ljava.lang.Object;, [array(java.lang.Object, [1, 4, 7]), array(java.lang.Object, [2, 5, 8]), array(java.lang.O...      array.array               
  dataDirectly                    PrettyPrinter failed: 'could not get attribute dataDirectly'                                                                  <Unknown type>            
  datasetContainsNulls            λ()                                                                                                                           instancemethod           
  equals                          λ(<java.lang.Object>)                                                                                                         instancemethod           
  getAsXML                        u'H4sIAAAAAAAAALOxr8jNUShLLSrOzM+zVTLUM1BSSM1Lzk/JzEu3VQoNcdO1ULK34+WySSm2s0nO\nz7GzSbEztNFPAdEmUNocTOuDZaFKjKBSplDaA...      instancemethod            
  getBulkQualityCodes             None                                                                                                                          instancemethod            
  getClass                        <type 'com.inductiveautomation.ignition.common.BasicDataset'>                                                                 instancemethod            
  getColumnAsList                 λ(<int>)                                                                                                                      instancemethod           
  getColumnCount                  3                                                                                                                             instancemethod            
  getColumnIndex                  λ(<java.lang.String>)                                                                                                         instancemethod           
  getColumnName                   λ(<int>)                                                                                                                      instancemethod           
  getColumnNames                  [a, b, c]                                                                                                                     instancemethod            
  getColumnType                   λ(<int>)                                                                                                                      instancemethod           
  getColumnTypes                  [class java.lang.Integer, class java.lang.Integer, class java.lang.Integer]                                                   instancemethod            
  getData                         array([Ljava.lang.Object;, [array(java.lang.Object, [1, 4, 7]), array(java.lang.Object, [2, 5, 8]), array(java.lang.O...      instancemethod            
  getPrimitiveValueAt             λ(<int>, <int>)                                                                                                               instancemethod           
  getQualityAt                    λ(<int>, <int>)                                                                                                               instancemethod           
  getRowCount                     3                                                                                                                             instancemethod            
  getValueAt                      λ(<int>, <int>) -OR- (<int>, <java.lang.String>)                                                                              instancemethod           
  hasQualityData                  False                                                                                                                         instancemethod            
  hashCode                        λ()                                                                                                                           instancemethod           
  notify                          λ()                                                                                                                           instancemethod           
  notifyAll                       λ()                                                                                                                           instancemethod           
  rowCount                        3                                                                                                                             int                       
  setAllDirectly                  λ(<java.util.List>, <java.util.List>, <[[Ljava.lang.Object;>)                                                                 instancemethod           
  setColumnNames                  λ(<java.util.List>)                                                                                                           instancemethod           
  setColumnTypes                  λ(<java.util.List>)                                                                                                           instancemethod           
  setData                         λ(<[[Ljava.lang.Object;>)                                                                                                     instancemethod           
  setDataDirectly                 λ(<[[Ljava.lang.Object;>)                                                                                                     instancemethod           
  setFromXML                      λ(<java.util.List>, <java.util.List>, <java.lang.String>, <int>)                                                              instancemethod           
  setValueAt                      λ(<int>, <int>, <java.lang.Object>)                                                                                           instancemethod           
  toString                        u'Dataset [3R \u2179 3C]'                                                                                                     instancemethod            
  wait                            λ() -OR- (<long>) -OR- (<long>, <int>)                                                                                        instancemethod           
```

