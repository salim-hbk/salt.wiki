Folks are welcome to contribute for the project.

How to use:

      DialogDatePicker(activity, object : DialogDatePicker.OnDatePickerValueSet {
            override fun onDateSet(year: Int, month: Int, day: Int) {
                val thisYear = year
                val thisMonth = month + 1
                val today = day

            }

        }).showDatePickerDialog()