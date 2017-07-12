Notes to add a callback for before_save

https://github.com/cycomachead/capybara-screenshot/commit/eb7b09035fa516589c8c6b97393382bc63aa4e6b

Use case: I want to call Timecop.return - but this needs to be called before initialize - which callback might not make sense.