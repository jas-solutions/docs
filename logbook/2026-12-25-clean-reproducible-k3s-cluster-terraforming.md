# Reproducible terraforming

Again a lot of ping pong with AI about how to configure terraform following best practice and no bad surprises using `terraform destroy` and after destroying `terraform start` again.
On the first try all the 3 nodes hat new random IP addresses in subnetz mask CIDR 10.17.3.X/24.
`k3s-server` was fixed to 10.17.3.10 and the two agents had the result of the server IP plus their cound index.

