
***
### As a summary this is what the program does:

### 1. Read URL www.mystore411.com

### 2. For each category(i) do:
###       read ../store/category/<catagory(i)
###    3. For each business found in category(i) do:
###           read ../store/listing/<store_id>/Canada/<business_name>
###        4. if state(i) found ( colspan = 4):
###              read ../store/list_state/<store_id>/<province>/Canada/<business_name>
###              5. if city(i) found (colspan = 3):
###                    read ../store/list_city/<store_id>/<province>/<city>/Canada/<business_name>
### 
###                    read ../store/view/<store_id>/Canada/<business_name>-<city>
###                    write output
###                 else:
###                    read ../store/view/<store_id>/Canada/<business_name>-<city>
###                    write output
###           else:
###               read ../store/view/<store_id>/Canada/<business_name>-<city>
###               write output

