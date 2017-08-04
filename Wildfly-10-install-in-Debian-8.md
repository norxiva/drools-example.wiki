# WildFly 10 install in Debian 8

    wget http://download.jboss.org/wildfly/10.1.0.Final/wildfly-10.1.0.Final.tar.gz
    tar xvf wildfly-10.1.0.Final.tar.gz
    sudo mkdir -p /usr/local/wildfly
    sudo mv wildfly-10.1.0.Final /usr/local/wildfly/

    cd /usr/local/wildfly
    sudo cp docs/contrib/scripts/init.d/wildfly-init-debian.sh /etc/init.d/wildfly
    sudo update-rc.d wildfly defaults
    sudo ln -s /usr/local/wildfly/wildfly-10.1.0.Final /opt/wildfly

    sudo addgroup wildfly
    sudo useradd -g wildfly wildfly
    sudo chown wildfly:wildfly -R /opt/wildfly
    sudo chown wildfly:wildfly -R /usr/local/wildfly/wildfly-10.1.0.Final

    sudo vi /usr/local/wildfly/wildfly-10.1.0.Final/standalone/configuration/standalone.xml

    <interfaces>
        <interface name="management">
            <!--
            <inet-address value="${jboss.bind.address.management:127.0.0.1}"/>
            -->
            <any-address/>
        </interface>
        <interface name="public">
            <!--
            <inet-address value="${jboss.bind.address:127.0.0.1}"/>
            -->
            <any-address/>
        </interface>
    </interfaces>

    sudo service wildfly start

open your browser using url: http://ip_address:8080(wildfly welcome page).


