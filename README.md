# Sports-Equipment-on-Rent
The SIU Dubai Sports Centre rents equipment to students. The system must repeatedly accept rental charges, skip invalid charges, apply an eligible member discount, and decide whether equipment can be released.

#Open in Colab
[Open in Colab](https://colab.research.google.com/github/ardhra-tech/Sports-Equipment-on-Rent/blob/main/project.ipynb)

## Libraries
gradio

## How to launch
1. Download or clone this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Open `project.ipynb` in Jupyter or Google Colab.
4. Run all cells (Runtime > Run all in Colab).
5. Click the local or public link Gradio prints to open the app.

## Sample inputs
| Field | Example value |
|-------|---------------|
| Student Name | 'Sara' |
| Student ID | 'BCA10001' |
| Equipment Name | 'Volley Ball' |
| Unit Price | 12.5 |
| Quantity | 3 |

Expected output: The credentials of the active student is shown. The cart gets updated for every valid entry and a receipt is generated once payment is complete and membership status is confirmed.

## Invalid input example
Enter ` ` in Student Name: the app shows the validation message "Enter a non-blank value for student name".
Enter ` ` in Student ID: the app shows the validation message "Enter a non-blank value for student ID".
Enter ` ` in Equipment Name: the app shows the validation message "Enter a non-blank item, like ‘Volley Ball’".
Enter `-2` in Unit Price: the app shows the validation message "Enter a valid number, like '12.5'".
Enter `-2` in Quantity: the app shows the validation message "Enter a valid number, like '3'".

## Test log
See `CA 4-Phase 2(Errors).docx` (normal, boundary and invalid tests).

## Team members
Ardhra
