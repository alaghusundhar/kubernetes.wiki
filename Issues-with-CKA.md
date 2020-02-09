

Error: context deadline exceeded


I have been getting the error when executing the below 

sudo ETCDCTL_API=3 etcdctl member list \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/ca.crt \
  --cert=/etc/kubernetes/pki/etcd-server.crt \
  --key=/etc/kubernetes/pki/etcd-server.key


After long troubleshooting I found the issue with the way I generated the certificate for etc server due to which has been failing 


openssl x509 -req -in etcd-server.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out etcd-server.crt -extensions v3_req -extfile openssl-etcd.cnf -days 1000

As you see above only for etcd there are some addition parameters which are related with the extensions which I missed to specify while generating the certificates . I had regenerated the certificates with the correct parameters to fix the issue .