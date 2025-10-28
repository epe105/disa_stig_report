# disa_stig_report

# Build the image in OpenShift
oc new-build --name disa-stig-report --binary --strategy=docker -n mcp-servers

# Start the build with your files
oc start-build disa-stig-report --from-dir=. --follow -n mcp-servers

# Deploy it
oc new-app disa-stig-report -n mcp-servers

# Expose via route
oc expose service/disa-stig-report -n mcp-servers