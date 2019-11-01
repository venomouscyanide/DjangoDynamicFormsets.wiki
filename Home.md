# Steps involved to implement dynamic formsets in Django 
## Have the below script snippet in your template
```
<script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>
<script src="{% static "js/dynamic_formsets.js" %}"></script>
  <script type="text/javascript">
    $(function () {
      $('.add-row').click(function () {
        return addForm(this, 'your_formset_prefix');
      });
      $('.delete-row').click(function () {
        deleteForm(this, 'your_formset_prefix');
      })
    })
  </script>
```
Do note
* **"your_formset_prefix"** should be the prefix you assign to your formset
* **dynamic_formsets.js** contains the JS related to addition and deletion of forms. It is crucial to import this.
* Make sure you have jquery-1.11.0

## Have your form structured as a table.  
An example form.

```
<table class="table table-striped" id="dynamic_form_table">
  <tbody>
  {% for form in your_formset.forms %}
    <tr class="dynamic-form">
      <td>
        {% form form=form %}
        {% endform %}
      </td>

      <td id="delete-button">
        <button id="remove-{{ form.prefix }}-row"
                class="delete-row btn">Delete
        </button>
      </td>
    </tr>
  {% endfor %}
  </tbody>
</table>
```

Required in your form:
* **"your_formset"** should be the actual formset context variable being passed.
* Have the table id as **"dynamic_form_table"** . 
Every dynamically added form will be added as a new row in the table with this ID.
* Have the row that contains your form use class as **"dynamic-form"** . 
This id is used by delete function in JS to dynamically delete the form. 
* Use the delete button ID and class as in the example above. 
The JS delete form code will be using the **id **.

## Have an empty form in your template.
This form will be cloned when you click the Add form button

Example:

```
<table class="table table-striped">
  <tbody>
  <tr class="dynamic-form-adder" style="display: none">
    <td>
      {% form form=your_formset.empty_form %}
      {% endform %}
    </td>
    <td id="delete-button">
      <button id="remove-{{ your_formset.prefix }}-__prefix__-row"
              class="delete-row btn">Delete
      </button>
    </td>
  </tr>
  </tbody>
</table>

```
Required in your empty form:
* **"your_formset"** should be the name of your formset.
* Make sure the row that contains your empty form has class as **"dynamic-form-adder"**
* Make sure the id and class for the delete form button is as given in the example empty form above
ie; **id="remove-__prefix__-row" class="delete-row"**

## Finally add the button to add a new form dynamically
Example add button:
```
<button class="add-row btn" id="add_brand">+ Add Brand</button>
```
Required in your add button:
* Class should be **"add-row"**

Refer to [Template](https://github.com/venomouscyanide/DjangoDynamicFormsets/blob/master/django_dynamic_formsets/templates/examples/example_1.html), [JS](https://github.com/venomouscyanide/DjangoDynamicFormsets/blob/master/django_dynamic_formsets/static/js/dynamic_formsets.js) for seeing this code in action 👌🏻