The reports are generated with the following commands:

### prowler

1. `./prowler -p $PROFILE | ansi2html -la > dirty_report.html`
1. `sed 's/ACCOUNTID/XXXXXXXXXXXX/g' dirty_report.html > report.html`

### scoutsuite

1. `source venv/bin/activate`
1. `scout aws --profile $PROFILE --regions us-east-1`