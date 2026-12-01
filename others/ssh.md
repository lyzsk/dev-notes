# ssh

`ssh -N` 登录成功后什么都不显示

比如:

`ssh -v -p <local_port_num> -N -L <target_port_num>:127.0.0.1:<target_port_num> <username>@<ip_addr>`

`netstat -ano | findstr :<target_port_num>`

`tasklist /FI "PID eq 145368"`
