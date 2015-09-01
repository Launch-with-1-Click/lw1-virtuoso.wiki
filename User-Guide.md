## Login to conductor
Once your AMI is running, enter the Public DNS into your web browser to access the Virtuoso interface.
* Visit http://{hostname}:8890/
* Login with User: dba Password: {your instance_id}


## Manage Service

The virtuoso process is managed under init.d.
* `service virtuoso (start|stop|restart|status)`

## FAQ

### How do I set up SSL/TLS?

We recommend configuring HTTPS Endpoints through the Virtuoso Conductor with CA your own CA certificate.  
Please see official document.

- http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VirtSetupSSLVirtuoso

