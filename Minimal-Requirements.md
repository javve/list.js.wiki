Here is a checklist to review if your sort or search is not working:

1. Indicate the table's parent element ID when calling list.js
2. The table's tbody must have the class list
3. If the table already has items (most cases), the options' valueNames parameter is mandatory. These values are the class name of the columns you want to sort (class name defined in EACH td, not on the th - although you can also add it to the th).
4. The table headers used for sorting must have a class of name "sort"
5. The table headers used for sorting must have a attribute "data-sort" with a value matching the name of the column's class name to be sorted
6. For search, the input field must be in the same div called in the constructor, and have the class "search"