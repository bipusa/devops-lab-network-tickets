# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom:    curl could not resolve the host i.e. could not find the ip address.
- My hypothesis: is that DNS/name resoultion is failing.
- Command that proved it, and what it showed: I used the command provided in the lap itself to come to my hypothesis:
 getent hosts shop.clippy.test (showed no output)
 getent hosts orders.clippy.test (displayed the ip address)
- Cause: shop.clippy.test is missing ip address in /etc/hosts
- Fix: added 127.0.0.1  shop.clippy.test in /etc/hosts, then confirmed with getent hosts shop.clippy.test . Now it resolved the ip address

## blog.clippy.test

- Symptom: providing the curl command returned an error saying could not reach upstream connection refused, which means nothing is listening on this port.
- My hypothesis: I believe either the port 9112 was wrongly configured or missing.
- Command that proved it, and what it showed: I looked up for active listening port using command sudo ss -ltnp and compared. I could not found the port 9112.
- Cause: Since there is no port 9112 available, no service is listening on that port. 
- Fix: I used nano editor to open and fix port number 9012 with 9112 inside /etc/clippy/lab/routes.conf

## reports.clippy.test

- Symptom: is the error message 504 gate timeout error. took 2 secs
- My hypothesis: The backend is responding but it is taking longer than the gateway's timeout setting.
- Command that proved it, and what it showed: tested the backend using time curl -s http://127.0.0.1:9103 and the page took 4 seconds instead of 2 seconds.
- Cause: The backend is slow 4 seconds compared to gateway timeout whihc is only 2 seconds. Thats why the gateway gives up before backend finishes processing.
- Fix (now), and the better long-term fix: For now increasing timeout to more than 4 seconds, I chose 6 seconds in the reports /etc/clippy-lab/routes.conf and saving it.  But for the long term, it is better if report doesnot take 4 sec every time. optimizing the application or database queries, so it responds faster. 

## admin.clippy.test

- Symptom: The error message "could not reach upstream 127.0.0.2:9104 ... Connection refused" similar to ticket 2.
- My hypothesis: Could be again the port or IP address configuration. Since port it correct, gateway might use wrong IP address.
- Command that proved it, and what it showed: running command "sudo ss -ltn" where it showed the admin backend listening to 127.0.0.1:9014
- Cause: The upstream IP address is pointing to 127.0.0.2:9104
- Fix, and why not 0.0.0.0: Changing the admin upstream in /etc/clippy-lab/routes.conf to: 127.0.0.1:9104.

Why not 0.0.0.0 because it means listen on all IPv4 network interfaces. It is mainly used as a server's listening address, not as the destination address for a client connnection.
