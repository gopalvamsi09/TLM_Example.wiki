# UVM TLM EXAMPLE  

This UVM TLM example uses put ports, get ports and TLM FIFOs to build a testbench that has TLM ports at different levels.

![t](https://user-images.githubusercontent.com/113415528/200115097-27b77d5d-f9fd-4301-bb65-a1d6e6ff9238.png)

                        Fig 1: Image of testbench.

## Packet
A class called "packet" that will be transferred to the all the components of the testbench. It has two variables 'a' and 'b' that will be randomized before sending.  

```
class packet extends uvm_object;
  rand bit[3:0] a;
  rand bit[2:0] b;

  `uvm_object_utils_begin(packet)
  `uvm_field_int(a,UVM_ALL_ON)
  `uvm_field_int(b,UVM_ALL_ON)
  `uvm_object_utils_end

  function new(string name="packet");
    super.new(name);
  endfunction

endclass
```  
## Subcomponent1
A class called 'subcomp1' is created that uses 'uvm_blocking_put_port' that accepts a data object of the packet and randomized and sent via put port handle by calling put() method. Many such packets can be send via simple repet loop.

```
class subcomp1 extends uvm_component;
  `uvm_component_utils(subcomp1)

  uvm_blocking_put_port#(packet) m_put_port;
  int m_tx;

  function new(string name="subcomp1",uvm_component parent=null);
    super.new(name,parent);
  endfunction

  virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    m_put_port=new("m_put_port",this);
  endfunction

  virtual task run_phase(uvm_phase phase);

    repeat(m_tx) begin
      packet pkt=packet::type_id::create("pkt");
      void'(pkt.randomize());
      #50;
      `uvm_info("subcomp1","Packet sent to ComponentA of TLM FIFO",UVM_LOW);
      pkt.print(uvm_default_line_printer);
      m_put_port.put(pkt);
      `uvm_info("subcomp1","done",UVM_LOW);
    end

  endtask
endclass
```  
## componentA
The class componentA has the subcomponent1 that has connected to the TLM FIFO of depth 2 since componentA and componentB transfer rates are different. The componentA uses the uvm_blocking_get_export to transfer packet to the componentB. At every 40ns the TLM FIFO is checked for whether it is full or not.
```
class componentA extends uvm_component;
  `uvm_component_utils(componentA)

  function new(string name="componentA",uvm_component parent=null);
    super.new(name,parent);
  endfunction

  subcomp1 m_comp1;
  int m_tx;

  uvm_tlm_fifo#(packet) m_tlm_fifo;
  uvm_blocking_get_export#(packet) m_get_export;

  virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);

    m_comp1 = subcomp1::type_id::create("m_comp1",this);
    m_tlm_fifo = new("m_tlm_fifo",this,2);
    m_get_export = new("m_get_export",this);
    m_comp1.m_tx = m_tx;

  endfunction

  virtual function void connect_phase(uvm_phase phase);
    super.connect_phase(phase);
    m_comp1.m_put_port.connect(m_tlm_fifo.put_export);
    this.m_get_export.connect(m_tlm_fifo.get_export);
 endfunction

  virtual task run_phase(uvm_phase phase);
    forever begin
      #40 if(m_tlm_fifo.is_full())
            `uvm_info("COMPA","component A: TLM FIFO is full!",UVM_MEDIUM);
          end
   endtask

 endclass
```  
## subcomponent2
The class subcomp2 is created and has the delay to get packet and uses the uvm_blocking_get_port to get the data of type packet at every 100ns and transfer it through uvm_blocking_put_port.

```
class subcomp2 extends uvm_component;
 `uvm_component_utils(subcomp2)

  function new(string name="subcomp2",uvm_component parent=null);
    super.new("name",parent);
  endfunction

  uvm_blocking_get_port#(packet) m_get_port;
  uvm_blocking_put_port#(packet) m_put_port;
  int m_tx;

  virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    m_get_port = new("m_get_port",this);
    m_put_port = new("m_put_port",this);
  endfunction

  virtual task run_phase(uvm_phase phase);
    packet pkt;
    repeat(m_tx) begin
      #100;
      m_get_port.get(pkt);
      `uvm_info("SUBCOMP2","packet recieved from component A",UVM_LOW);
     pkt.print(uvm_default_line_printer);
      m_put_port.put(pkt);
      `uvm_info("SUBCOMP2","subcomp2 is done",UVM_MEDIUM);
    end
  endtask

endclass
```  
## subcomponent3  

The subcomponent3 has slightly delay than the other components. It uses the uvm_blocking_get_port to get the data at every 200ns. 

```
class subcomp3 extends uvm_component;
  `uvm_component_utils(subcomp3)

  function new(string name="subcomp3",uvm_component parent);
    super.new(name,parent);
  endfunction

  uvm_blocking_get_port#(packet) m_get_port;

  virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    m_get_port = new("m_get_port",this);
  endfunction

  virtual task run_phase(uvm_phase phase);
    packet pkt;
    forever begin
      #200;
      m_get_port.get(pkt);
      `uvm_info("SUBCOMP3","packet recieved from component B of tlm fifo",UVM_MEDIUM);
      pkt.print(uvm_default_line_printer);
      `uvm_info("SUBCOMP3","subcomp3 is done",UVM_MEDIUM);
    end
  endtask

endclass
```  
## componentB
The class componentB has 2 subcomponents subcomp2 and subcomp3 and one TLM FIFO in between the two subcomponents because these two subcomponents has different transfer rates. The componentB uses uvm_tlm_fifo port for TLM FIFO and uvm_blocking_get_port to get the data packets from componentA. Here also the TLM FIFO is checked whether it is full or not for every 50ns.
```
class componentB extends uvm_component;
  `uvm_component_utils(componentB)

  function new(string name = "componentB",uvm_component parent = null);
    super.new(name,parent);
  endfunction

  uvm_tlm_fifo#(packet) m_tlm_fifo;
  uvm_blocking_get_port#(packet) m_get_port;
  subcomp2 comp2;
  subcomp3 comp3;
  int m_tx;

  virtual function void build_phase(uvm_phase phase);
  super.build_phase(phase);
  comp2 = subcomp2::type_id::create("comp2",this);
  comp3 = subcomp3::type_id::create("comp3",this);
  m_tlm_fifo = new("m_tlm_fifo",this,2);
  m_get_port = new("m_get_port",this);
  comp2.m_tx = m_tx;
endfunction

virtual function void connect_phase(uvm_phase phase);
  super.connect_phase(phase);
  comp2.m_get_port.connect(this.m_get_port);
  comp2.m_put_port.connect(m_tlm_fifo.put_export);
  comp3.m_get_port.connect(m_tlm_fifo.get_export);
endfunction

  virtual task run_phase(uvm_phase phase);

  forever begin
    #50 if(m_tlm_fifo.is_full())
      `uvm_info("COMPB","COMPONENT B: TLM FIFO is full!",UVM_MEDIUM);
    end

  endtask
endclass
```  
## ENV
The env class is the top level class in which componentA and componentB are instantiated directly within this class. In this example the connection between the both components can be done in the connect phase of the env.  
```
class env extends uvm_env;
  `uvm_component_utils(env)

  function new(string name = "env",uvm_component parent = null);
    super.new(name,parent);
  endfunction

  componentA compA;
  componentB compB;
  int m_tx;

  virtual function void build_phase(uvm_phase phase);
    super.build_phase(phase);
    compA = componentA::type_id::create("compA",this);
    compB = componentB::type_id::create("compB",this);
    std::randomize(m_tx) with {m_tx inside {3};};
    `uvm_info("ENV",$sformatf("created %0d packets in total",m_tx),UVM_LOW);
    compA.m_tx = m_tx;
    compB.m_tx = m_tx;
  endfunction

  virtual function void connect_phase(uvm_phase phase);
  super.connect_phase(phase);
compB.m_get_port.connect(compA.m_get_export);
endfunction

  virtual task run_phase(uvm_phase phase);
    super.run_phase(phase);
    phase.raise_objection(this);
    #5000;
    phase.drop_objection(this);
  endtask

endclass
```  
## module
Testbench module is initiated in the following code.
``` 
`include "uvm_macros.svh"
import uvm_pkg::*;

`include "packet.sv"
`include "subcomp1.sv"
`include "componentA.sv"
`include "subcomp2.sv"
`include "subcomp3.sv"
`include "componentB.sv"
`include "environment.sv"

module tb;
initial begin
  run_test("env");
end
endmodule
```  

**output:**  

![image](https://user-images.githubusercontent.com/113415528/200237306-f7840e5c-39e1-4a61-b117-aff6cc4c54e9.png)
 

                                Fig 2: Output image  

As per the code the 3 packets are generated and sent from the subcomp1 to componentA: TLM FIFO for every 50ns. S0 at each 50,100 and 150ns the packets are forwarded from subcomp1 to componentA:TLM FIFO. The subcomponent2 receives these packets one by one at every 100ns. So the three packets are received to the subcomponent2 at 100,200 and 300ns. Then the subcomponent2 forwarded these packets to the componentB: TLM FIFO. The subcomponent3 receives the packets at every 200ns. So the three packets are received to the subcomponent3 at 200,400 and 600ns. The TLM FIFOs(depth 2) of componentA and componentB  is checked for full or not for every 40ns and 50ns respectively. So here the componentA:TLM FIFO is full at 160ns. The componentB:TLM FIFO is full at 300 and 350ns.   

