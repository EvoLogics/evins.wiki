== Compile ==

Go to the directory with checked out '''evins''' and run:
<source lang="bash">
make
</source>

== Configuration file ==

In the example below is assumed, that you have two 2 EvoLogics modems with IP addresses 192.168.0.178 and 192.168.0.179. Each of the modem has 3 opened ports 9200, 9201 and 9202 (one port for one network protocol). 
Configured network protocols:
9200 - flooding routing protocol (sncfloodr)
9201 - static routing protocol (staticr)
9202 - information carrying routing protocol (icrpr)

Create configuration file ''/usr/local/etc/fsm.conf'':
<source lang="bash">
{module, mux_nl1, [{role,nl_mux,iface,{socket,"0.0.0.0",10001,server}},
                {role,nl_mux,iface,{socket,"127.0.0.1",1111,client}},
                {role,nl_mux,iface,{socket,"127.0.0.1",1112,client}},
                {role,nl_mux,iface,{socket,"127.0.0.1",1113,client}},
               {mfa,mod_mux_nl,run,[ ]}]}.


{module, mux_nl2, [{role,nl_mux,iface,{socket,"0.0.0.0",10002,server}},
                {role,nl_mux,iface,{socket,"127.0.0.1",2001,client}},
                {role,nl_mux,iface,{socket,"127.0.0.1",2002,client}},
                {role,nl_mux,iface,{socket,"127.0.0.1",2003,client}},
               {mfa,mod_mux_nl,run,[ ]}]}.


{module, alh1, [{role,at,iface,{socket,"192.168.0.178",9200,client}},
               {role,alh,iface,{socket,"127.0.0.1",1101,server}},
               {mfa,mod_mac,run,[{mac_protocol,csma_alh}]}]}.

{module, nl1,  [{role,alh,iface,{socket,"127.0.0.1",1101,client}},
              {role,nl,iface,{socket,"127.0.0.1",1111,server}},
              {mfa,mod_nl,run,[{nl_protocol,sncfloodr}, {local_addr,1}]}]}.




{module, burst_alh1, [{role,at,iface,{socket,"192.168.0.178",9201,client}},
               {role,alh,iface,{socket,"127.0.0.1",1102,server}},
               {mfa,mod_mac,run,[{mac_protocol,mac_burst}]}]}.

{module, burst_nl1,  [{role,alh,iface,{socket,"127.0.0.1",1102,client}},
              {role,nl,iface,{socket,"127.0.0.1",1112,server}},
              {mfa,mod_nl,run,[{nl_protocol,staticr}, {local_addr,1}]}]}.



{module, alh_icrp_1, [{role,at,iface,{socket,"192.168.0.178",9202,client}},
               {role,alh,iface,{socket,"127.0.0.1",1103,server}},
               {mfa,mod_mac,run,[{mac_protocol,csma_alh}]}]}.

{module, nl_icrp_1,  [{role,alh,iface,{socket,"127.0.0.1",1103,client}},
              {role,nl,iface,{socket,"127.0.0.1",1113,server}},
              {mfa,mod_nl,run,[{nl_protocol,icrpr}, {local_addr,1}]}]}.


{module, alh2, [{role,at,iface,{socket,"192.168.0.179",9200,client}},
               {role,alh,iface,{socket,"127.0.0.1",2101,server}},
               {mfa,mod_mac,run,[{mac_protocol,csma_alh}]}]}.

{module, nl2,  [{role,alh,iface,{socket,"127.0.0.1",2101,client}},
              {role,nl,iface,{socket,"127.0.0.1",2001,server}},
              {mfa,mod_nl,run,[{nl_protocol,sncfloodr}, {local_addr,2}]}]}.



{module, burst_alh2, [{role,at,iface,{socket,"192.168.0.179",9201,client}},
               {role,alh,iface,{socket,"127.0.0.1",2102,server}},
               {mfa,mod_mac,run,[{mac_protocol,mac_burst}]}]}.

{module, burst_nl2,  [{role,alh,iface,{socket,"127.0.0.1",2102,client}},
              {role,nl,iface,{socket,"127.0.0.1",2002,server}},
              {mfa,mod_nl,run,[{nl_protocol,staticr}, {local_addr,2}]}]}.



{module, alh_icrp_2, [{role,at,iface,{socket,"192.168.0.179",9202,client}},
               {role,alh,iface,{socket,"127.0.0.1",2103,server}},
               {mfa,mod_mac,run,[{mac_protocol,csma_alh}]}]}.

{module, nl_icrp_2,  [{role,alh,iface,{socket,"127.0.0.1",2103,client}},
              {role,nl,iface,{socket,"127.0.0.1",2003,server}},
              {mfa,mod_nl,run,[{nl_protocol,icrpr}, {local_addr,2}]}]}.

</source>

Modules mux_nl1 and mux_nl2 open ports 10001 and 10002, which are configures as network layer multiplexer. So the user has one port with network layer interface to work with all 3 configured routing protocols(sncfloodr, staticr, icrpr).

== Run ==

Go to the directory with checked out **evins** and run:
<source lang="bash">
_rel/evins/bin/evins console 
</source>
in two another terminal windows run:
<source lang="bash">
> nc localhost 10001
</source>
and
<source lang="bash">
> nc localhost 10002
</source>


=== Run discovery ===