In order to emulate your own Core in FPGA. Make Sure you have [F4PGA Toolchain](https://f4pga-examples.readthedocs.io/en/latest/getting.html#getting) installed

## Step 00: Attach you SBT Core Project into SoC-Now. 

First paste your Core SBT Project inside the SoC-Now root directory.

In `build.sbt` add your Core project this way

```scala
/* ... */

lazy val mycore = (project in file("mycore"))

/* .. */

  .dependsOn(caravan, jigsaw, nucleusrv, ccache, mycore)
```

## Step 01: Memories should be attached from outside the Core
If not already, you should have memory connections forwarded to the Top of the Core. So, that they can be attached via Bus (Caravan).

**Recommended** Use Caravan Abstract Classes to make your memory interfaces forward to the Top.

OR Easier way is to make your own classes of caravan supported pins and attach to the Core.

```scala
class MemRequestIO extends Bundle {
  val addrRequest: UInt = Input(UInt(32.W))
  val dataRequest: UInt = Input(UInt(32.W))
  val activeByteLane: UInt = Input(UInt(4.W))
  val isWrite: Bool = Input(Bool())
}

class MemResponseIO extends Bundle {
  val dataResponse: UInt = Input(UInt(32.W))
}

class Core() extends Module {
  val io = IO(new Bundle {

    /* ... */

    val dmemReq = Decoupled(new MemRequestIO)
    val dmemRsp = Flipped(Decoupled(new MemResponseIO))

    val imemReq = Decoupled(new MemRequestIO)
    val imemRsp = Flipped(Decoupled(new MemResponseIO))

  })

  val MEM = Module(new MemoryFetch)

  val IF = Module(new InstructionFetch).io

  io.imemReq <> IF.coreInstrReq
  IF.coreInstrResp <> io.imemRsp

  /****************
   * Memory Stage *
   ****************/

  io.dmemReq <> MEM.io.dccmReq
  MEM.io.dccmRsp <> io.dmemRsp
}

```


## Step 02: Attach your Core to the SoC-Now Interface.

In `Generator.scala` line 354, replace the NucleusRV Core instance with your Core.

```scala
import mycore.componenets.Core

/* ... */

val core = Module(new Core)
```




