# UVM TLM EXAMPLE  

This UVM TLM example uses put ports, get ports and TLM FIFOs to build a testbench that has TLM ports at different levels.

![t](https://user-images.githubusercontent.com/113415528/200115097-27b77d5d-f9fd-4301-bb65-a1d6e6ff9238.png)

                        Fig 1: Image of testbench.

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

A class called 'subcomp1' is created that uses 'uvm_blocking_put_port' that accepts a data object of the packet and randomized and sent via put port handle by calling put() method. 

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