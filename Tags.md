# Поддерживаемые теги и их атрибуты

### table
`<table border align width height bgcolor></table>`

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
`<tr bgcolor repeat pbr knext></tr>`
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
`<td border align valign width height bgcolor colspan rowspan nowrap family size color></td>`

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