## Разметка. Поддерживаемые теги и их атрибуты.

### table
`<table align bgcolor border height width></table>`

<table border="1">
      <tr> 
        <td align="center">Атрибут</td>
        <td align="center">Допустимые значения</td>
        <td align="center">Описание</td>
      </tr>
      <tr> 
        <td>align</td>
        <td>left,center,right</td>
        <td>Выравнивание таблицы относительно страницы</td>
      </tr>
      <tr> 
        <td>bgcolor</td>
        <td>#xxxxxx</td>
        <td>цвет фона таблицы (напр. bgcolor="#FF0000" - красный)</td>
      </tr>
      <tr> 
        <td>border</td>
        <td>int >= 0</td>
        <td>Толщина границ таблицы</td>
      </tr>
      <tr> 
        <td>height</td>
        <td>int</td>
        <td>Высота таблицы</td>
      </tr>
      <tr> 
        <td>width</td>
        <td>int или int%</td>
        <td>Ширина таблицы. Может быть задана как в абсолютных единицах (напр. width="240"), так и в процентах (напр. width="100%")</td>
      </tr>
    </table>

### tr
`<tr bgcolor knext pbr repeat></tr>`
<table border="1">
      <tr> 
        <td align="center">Атрибут</td>
        <td align="center">Допустимые значения</td>
        <td align="center">Описание</td>
      </tr>
      <tr> 
        <td>bgcolor</td>
        <td>#xxxxxx</td>
        <td>цвет фона строки (напр. bgcolor="#FF0000" - красный)</td>
      </tr>
      <tr> 
        <td>knext</td>
        <td>не указывается</td>
        <td>knext - keep with next row, т.е. этот атрибут требует, чтобы следующая строка обязательно была отрисована вместе с этой. Не требуется, если указан атрибут repeat</td>
      </tr>
      <tr> 
        <td>pbr</td>
        <td>не указывается</td>
        <td>pbr- page break before. Этот атрибут требует, чтобы сразу за этой строкой произошёл разрыв страницы. Будет проигнорирован, если указан repeat</td>
      </tr>
      <tr> 
        <td>repeat</td>
        <td>не указывается</td>
        <td>Строка с этим атрибутом будет повторяться на каждой странице с этой таблицей. Удобно использовать для заголовков таблиц.</td>
      </tr>
    </table>

Также тег <tr> может иметь все атрибуты, которые доступны для тега td. При наличии таких атрибутов, они будут распределены всем ячейкам, которые есть в этой строке.

### td
`<td align bgcolor border color colspan family flex height hpad lh nowrap rowspan size valign vpad width></td>`

<table border="1">
      <tr> 
        <td align="center">Атрибут</td>
        <td align="center">Допустимые значения</td>
        <td align="center">Описание</td>
      </tr>
      <tr> 
        <td>align</td>
        <td>left,center,right,justify</td>
        <td>Выравнивание по горизонтали содержимого ячейки</td>
      </tr>
      <tr> 
        <td>bgcolor</td>
        <td>#xxxxxx</td>
        <td>цвет фона ячейки (напр. bgcolor="#FF0000" - красный)</td>
      </tr>
      <tr> 
        <td>border</td>
        <td>int >= 0 или 'trbl'</td>
        <td>Если число, то задаётся толщина границ ячейки. Если строка, то вида 'xxxx', где x = 0 или 1. Например '1010' нарисует только верхнюю и нижнюю границу, '1001' - только верхнюю и левую.</td>
      </tr>
      <tr>
        <td>color</td>
        <td>#xxxxxx</td>
        <td>цвет текста ячейки (напр. bgcolor="#FF0000" - красный)</td>
      </tr>
      <tr> 
        <td>colspan</td>
        <td>int > 1</td>
        <td>Кол-во объединяемых столбцов справа</td>
      </tr>
      <tr> 
        <td>family</td>
        <td>Arial, Times, ...</td>
        <td>Название шрифта</td>
      </tr>
      <tr> 
        <td>flex</td>
        <td>float</td>
        <td>Пропорции ячейки для занятия свободного места в ширину. Работает как css-flex. Есть смысл задавать только если задан table:width и отсутствует td:width</td>
      </tr>
      <tr> 
        <td>height</td>
        <td>float</td>
        <td>Высота ячейки</td>
      </tr>
      <tr> 
        <td>hpad</td>
        <td>float</td>
        <td>Горизонтальные отступы текста от границ ячейки (по умолчанию = 1 или значению, переданному в SetCellPaddings())</td>
      </tr>
      <tr> 
        <td>lh</td>
        <td>float</td>
        <td>Междустрочный интервал внутри ячейки (по умолчанию = 1 или значению, переданному в SetSpacing())</td>
      </tr>
      <tr> 
        <td>nowrap</td>
        <td>не указывается</td>
        <td>В ячейке с этим атрибутом текст не будет автоматически переноситься.</td>
      </tr>
      <tr> 
        <td>rowspan</td>
        <td>int > 1</td>
        <td>Кол-во объединяемых строк снизу</td>
      </tr>
      <tr> 
        <td>size</td>
        <td>int</td>
        <td>Размер шрифта</td>
      </tr>
      <tr> 
        <td>style</td>
        <td>bold,italic,underline или b,i,u</td>
        <td>Стиль шрифта. Для стиля должен быть подключен соответствующий шрифт.</td>
      </tr>
      <tr> 
        <td>valign</td>
        <td>top,middle,bottom</td>
        <td>Выравнивание по вертикали содержимого ячейки</td>
      </tr>
      <tr> 
        <td>vpad</td>
        <td>float</td>
        <td>Вертикальные отступы текста от границ ячейки (по умолчанию = 1 или значению, переданному в SetCellPaddings())</td>
      </tr>
      <tr> 
        <td>width</td>
        <td>float</td>
        <td>Ширина ячейки</td>
      </tr>
    </table>

### font
`<font family size color></font>`

<table border="1">
      <tr> 
        <td align="center">Атрибут</td>
        <td align="center">Допустимые значения</td>
        <td align="center">Описание</td>
      </tr>
      <tr>
        <td>color</td>
        <td>#xxxxxx</td>
        <td>цвет текста внутри тега(напр. bgcolor="#FF0000" - красный)</td>
      </tr>
      <tr> 
        <td>family</td>
        <td>Arial, Times, ...</td>
        <td>Название шрифта</td>
      </tr>
      <tr> 
        <td>size</td>
        <td>int</td>
        <td>Размер шрифта</td>
      </tr>
      <tr> 
        <td>style</td>
        <td>bold,italic,underline или b,i,u</td>
        <td>Стиль шрифта. Для стиля должен быть подключен соответствующий шрифт.</td>
      </tr>
    </table>

### img
`<img src='/example.jpg' width='100' height='100'>`
Для вставки изображения в ячейку.

### br
`<br>`
Тег переноса строки.

Все теги, которые не входят в вышеприведённый список, будут распознаны как `<br>`.

Также можно использовать сущности `&nbsp;`,`&lt;` и `&gt;`