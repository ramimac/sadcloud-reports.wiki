The reports are generated with the following commands:

### prowler

1. `./prowler -p $PROFILE | ansi2html -la > dirty_report.html`
1. `sed 's/ACCOUNTID/XXXXXXXXXXXX/g' dirty_report.html > report.html`

### scoutsuite

1. `source venv/bin/activate`
1. `scout aws --profile $PROFILE`
1. `cd scoutsuite-report`
1. `sed 's/ACCOUNTID/XXXXXXXXXXXX/g' scoutsuite-results/scoutsuite_results_aws-basc.js > scoutsuite-results/scoutsuite_results_aws.js`
1. `mv scoutsuite-results/scoutsuite_exceptions_aws-basc.js scoutsuite-results/scoutsuite_exceptions_aws.js`
1. `mv aws-basc.html aws.html`
1. `sed -i 's/aws-basc.js/aws.js/g' aws.html`