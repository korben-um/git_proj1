<a id="title"></a>

<details>
  <summary> Table of Contents</summary>
  <ol>
    <li> <a href="#about-project">About project</a> </li>
    <li> <a href="#list-of-things">List of thids</a> </li>
    <li> <a href="#numbered-list-of-things">Numbered list of things</a> </li>
    <li> <a href="#text-formattings">Text formattings</a> </li>
    <li> <a href="#paragraph-lines">Paragraph lines</a>  </li>
    <li> 
      <a href="#codesys-commands">Codesys commands</a>
        <ul>
          <li> <a href="#as-a-local-var">1. As a local var</a> </li>
          <li> <a href="#as-an-input-var">2. As an input var</a> </li>
          <li> <a href="#quote-check">Quote check</a> </li>
        </ul>
    </li>
    <li> <a href="#links">Links</a> </li>
  </ol>
</details>

# The title

## About about project

This project is the testing of MarkDown markup. Second step is lists testing.

Btw, this is how the paragraph works.

## List of things

* first one
- second one with "-"
+ and the last one with "+"

## Numbered list of things
1. NUMBER ONE
2. NUMBER TWO
3. NUMBER THREE

## Text formattings
*Previous paragraph is about how list works*

**And this is how the italics and bold work**

***No comment***

_Or like this_

__Or like this__

___Or like this___


## Paragraph lines

***

---

___

<a href="#title">Back to top on the left</a>
<p align="right">
  <a href="#title">Back to top on the right</a>  
</p>

## Codesys commands

### Set/Reset  
`xBoolVar S= xSwitch;`
`xBoolvar R= xResetButton;`

### Reference using cases
#### As a local var
You just assign  the reference with `REF=` operator and use the reference as a common variable.
```st
VAR
  ref_stAlarms:        REFERENCE TO stAlarms;
  ref_SoftMotionAxis:  REFERENCE TO AXIS_REF_SM3;
END_VAR

  ref_stAlarms REF= stAxisAlarms;
  ref_SoftMotionAxis REF= ConveyorAxisECAT;

IF __ISVALIDREF(ref_stAlarms) AND __ISVALIDREF(ref_SoftMotionAxis) THEN
  ref_stAlarms.xError S= ref_SoftMotionAxis.IsError();
END_IF

```

#### As an input var
You have to pass a variable to input of the, for example, functional block, and then use it as a common variable.

With this method of using u get r/w access of the external variable in functional block.

```st
FUNCTION BLOCK fbPump
VAR_INPUT
  xStart:          REFERENCE TO BOOL;
  xStop:           REFERENCE TO BOOL;
  xExternalError:  BOOL;
  xReset:          BOOL;
END_VAR

VAR
  ErrorTRIG:       R_TRIG;
  LocalError:      BOOL;
END_VAR

VAR_OUTPUT
  xWork:           BOOL;
  xError:          BOOL;
END_VAR

xWork S= xStart;
xWork R= xStop;

ErrorTRIG(CLK:= xExternalError);
IF ErrorTRIG.Q THEN
  xStart := FALSE;
  xStop := FALSE;
  xWork := FALSE;
  xError := TRUE;
END_IF

xError R= xReset;
```

### Quote check
> "One software. All applications. Your automation solution." — CODESYS Group
***

## Links

* <https://github.com/korben-um>  
* [Check This one too](https://github.com/korben-um/git_proj1)  
* [README](https://github.com/korben-um/git_proj1/blob/master/README.md "Click here to check some notes")

|Name            |URL                 |Logo                                                                                                          |
|:-:              |-:                 |:-:                                                                                                        |
|VK              |https://vk.ru       |<img src="https://vk.ru/images/icons/pwa/apple/default.png?15" width =150 />                                   |
|google          |https://google.com  |![Google Logo](https://www.gstatic.com/images/branding/googleg/1x/googleg_standard_color_128dp.png)           |


<!-- Comment
another comment -->

[comment]: # (last comment)
[//]: # (last comment)

