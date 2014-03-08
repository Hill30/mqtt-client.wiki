# Certificate Setup
1. Obtain certificate (either official or self-signed). It comes in pfx format. This certificate file includes both private and public keys.
    Note: The only difference between trustStore and keyStore is the purpose they are used for. In SSL handshake purpose of trustStore is to provide keys to verify credentials against. and purpose of keyStore is to provide keys to be submitted for verification to the other side.

2. For ActiveMQ: https://access.redhat.com/site/documentation/en-US/Fuse_ESB/4.4.1/html-single/ActiveMQ_Security_Guide/index.html#CreateCerts

3. On Key and Trust stores: http://javarevisited.blogspot.com/2012/09/difference-between-truststore-vs-keyStore-Java-SSL.html#ixzz2tRwHfM3q

4. Download KeyStore Explorer GUI (open source) tool. http://keystore-explorer.sourceforge.net/downloads.php

## Create Broker keystore (no need for keytrust on the broker).
1. rename default broker.ks file provided in /conf directory to MQTTBroker.ks
2. Open mqtt_broker.ks and delete outdated certificate 
3. Import to mqtt_broker.ks PKF file which includes both Private and Public keys.
  
## Create Client keytrust (no need for keystore on the client). 
1. Using KeyStore Explorer create BKS type store MQTTClient.bks 
   Bouncy Castle - https://www.bouncycastle.org)
2. Extract public certificate from PKF in PEM format using eithr KeyStore Explorer or keytool command:
      keytool -export -alias client_cert -keystore MQTTBroker.ks -file cert_for_client
3. Import using KeyStore Explorer new exported broker public certificate to MQTTClient.bks

## Enable SSL support in the broker 
1. Ass SSL context following instructions on:
      https://activemq.apache.org/how-do-i-use-ssl.html
2. Remove Trust store from sslContext configuration. It's used only for dual-side SSL authentication.
   <sslContext>
     <sslContext keyStore="file:${activemq.base}/conf/AABBroker.ks"
                 keyStorePassword="password"/>
   </sslContext>

2. Changed SSL configuration for MQTT connection: 
         transportConnector name="mqtt+nio" uri="mqtt+nio+ssl://0.0.0.0:1883?

## Enable SSL support in the mqtt android client
1. Copy keytrust store to be used by client (AABClient.bks) into Assets folder
2. Update String resources
    a. brokerURL - needs to be starting with SSL.
    b. SSLClientStore - name of the keytrust file to be used by client (AABClient.bks)
    c. SSLClientStoragePswd - password for client keytrust file

## For Debugging
1. Set for transpontConnection trace=true
2. In Broker start=up file (activemq.bat) add SSL debugging option: SET ACTIVEMQ_DEBUG_OPTS=-Djavax.net.debug=ssl


