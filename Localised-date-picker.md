How to use:
![](https://drive.google.com/open?id=1M9mYyQUALcq-HFlKoxnYKvDfJ-y3DJzY)
      DialogDatePicker(activity, object : DialogDatePicker.OnDatePickerValueSet {
            override fun onDateSet(year: Int, month: Int, day: Int) {
                val thisYear = year
                val thisMonth = month + 1
                val today = day

            }

        }).showDatePickerDialog()
