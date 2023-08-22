```

import openpyxl

excel_file_path = 'your_excel_file.xlsx'  # Replace with your Excel file path

wb = openpyxl.load_workbook(excel_file_path)
sheet = wb.active

name_column = sheet['A']  # Select the entire column A

name_list = []
for cell in name_column[1:]:  # Skip the header row
    name_list.append(cell.value)

wb.close()

print(name_list)

```