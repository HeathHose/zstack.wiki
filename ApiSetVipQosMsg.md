参考https://help.ubnt.com/hc/en-us/articles/204911404-EdgeRouter-Set-traffic-policies-for-upload-download-and-VoIP

`#ceil burst queue-type 使用默认`

`#class 1-4095`

`set traffic-policy shaper client-down default bandwidth '100%'`

`set traffic-policy shaper client-down class 2 bandwidth '1mbit'`

`set traffic-policy shaper client-down class 3 match ADDR ip destination address '10.0.3.3/32'`

`set interfaces ethernet eth1 traffic-policy out 'client-down'`

`set traffic-policy limiter client-up class 1 bandwidth '512kbit'`

`set traffic-policy limiter client-up class 1 match ADDR ip source address '10.0.3.2/32'`

`set traffic-policy limiter client-up default bandwidth '1000mbit'`

`commit`

`save`

interfaces {

    ethernet eth1 {

        address 100.64.15.1/24

        duplex auto

        firewall {

            in {

                name eth1.in

            }

            local {

                name eth1.local

            }

        }

        smp_affinity auto

        speed auto

        traffic-policy {

            in client-up

            out client-down

        }

    }
    

}

traffic-policy {

    limiter client-up {

        class 1 {

            bandwidth 512kbit

            burst 1mb

            match ADDR {

                ip {

                    source {

                        address 10.0.3.2/32

                    }

                }

            }

            priority 20

        }

        default {

            bandwidth 1000mbit

            burst 15k

        }

    }

    shaper client-down {

        bandwidth 1000mbit

        class 2 {

            bandwidth 1mbit

            burst 15k

            match ADDR {

                ip {

                    destination {

                        address 10.0.3.3/32

                    }

                }

            }

            queue-type fair-queue

        }

        default {

            bandwidth 100%

            burst 15k

            queue-type fair-queue

        }

    }

}
