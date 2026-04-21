[Skip to main content](#__docusaurus_skipToContent_fallback)

# SBE Introduction

Copy Page

On this page

# SBE Introduction

## SBE Basics ​

### Core Features ​

- Binary transport : Market data is no longer delivered as text; instead, it is sent as a binary byte stream
compliant with the FIX SBE standard.
- Schema-driven : An XML Schema file is provided to define field offsets and lengths.
- Message mechanism : After a connection is established, the system uses a differentiated message encapsulation
mechanism. During the subscription phase, interaction is entirely based on JSON text frames. Once market data
streaming starts, the data switches to SBE-encoded binary frames. You can separate the processing logic by identifying
the underlying WebSocket frame opcode ( opCode ).

### Version Updates & Compatibility ​

- Regular upgrades : When new fields are added, the Schema ID remains unchanged and only the Version number is
increased. Existing logic remains backward compatible.
- Major changes : If an incompatible change occurs, a new Schema ID will be used. We will provide at least a 60-day gradual transition period, during which both the new and old protocols will be pushed in parallel.
- Integration requirement : Ensure your parser can recognize the Schema ID and Version in the message header, so it
can handle binary streams of different versions during the transition period.

### Channel Scope ​

| Channel | Fields | Update Frequency |
| --- | --- | --- |
| Depth50 (limited depth) | Price, quantity, order side | 20ms |
| BestBidAsk (BBO) | Best bid/ask price and order size | Real-time |
| Trade (public trades) | Trade price, trade size, trade side, timestamp | Real-time |

### Common Message Header ​

All SBE messages must include a fixed 8-byte header to enable parsing and identification of the subsequent data.

| Field | Type | Length (Byte) | Description |
| --- | --- | --- | --- |
| blockLength | uint16 | 2 | Root block length |
| templateId | uint16 | 2 | Unique channel identifier:  1001 : Depth50 channel  1002 : BBO channel  1003 : Public trade channel |
| schemaId | uint16 | 2 | Schema ID |
| version | uint16 | 2 | Schema version |

### SBE XML Template ​

```codeBlockLines_M058
<?xml version="1.0" encoding="UTF-8"?><sbe:messageSchema xmlns:sbe="http://fixprotocol.io/2016/sbe"                   package="com.upex.stream.sbe"                   id="1"                   version="2"                   semanticVersion="1.0.0"                   description="UPEX Market Data SBE Schema"                   byteOrder="littleEndian">        <types>        <!-- Message header -->        <composite name="messageHeader" description="Standard SBE Message Header">            <type name="blockLength" primitiveType="uint16" description="Root block length"/>            <type name="templateId" primitiveType="uint16" description="Template ID"/>            <type name="schemaId" primitiveType="uint16" description="Schema ID"/>            <type name="version" primitiveType="uint16" description="Schema version"/>        </composite>                <!-- Group size encoding -->        <composite name="groupSize16Encoding" description="Group size encoding">            <type name="blockLength" primitiveType="uint16"/>            <type name="numInGroup" primitiveType="uint16"/>        </composite>        <composite name="varString8" description="Variable length UTF-8 string.">            <type name="length" primitiveType="uint8"/>            <type name="varData" length="0" primitiveType="uint8" characterEncoding="UTF-8"/>        </composite>                <!-- Basic type definitions -->        <type name="timestampType" primitiveType="uint64" description="Timestamp in microseconds"/>        <type name="priceType" primitiveType="int64" description="Price mantissa"/>        <type name="sizeType" primitiveType="int64" description="Size mantissa"/>        <type name="sequenceType" primitiveType="uint64" description="Sequence number"/>        <type name="symbolType" primitiveType="char" length="24" description="Trading pair symbol"/>        <type name="exponentType" primitiveType="int8" description="Price/Size exponent"/>                <!-- Padding type library: supports all alignment scenarios for 0–7 bytes. -->        <type name="padding0" primitiveType="uint8" length="0" description="No padding needed"/>        <type name="padding1" primitiveType="uint8" length="1" description="1 byte padding for alignment"/>        <type name="padding2" primitiveType="uint8" length="2" description="2 bytes padding for alignment"/>        <type name="padding3" primitiveType="uint8" length="3" description="3 bytes padding for alignment"/>        <type name="padding4" primitiveType="uint8" length="4" description="4 bytes padding for alignment"/>        <type name="padding5" primitiveType="uint8" length="5" description="5 bytes padding for alignment"/>        <type name="padding6" primitiveType="uint8" length="6" description="6 bytes padding for alignment"/>        <type name="padding7" primitiveType="uint8" length="7" description="7 bytes padding for alignment"/>              <enum name="tradeSide" encodingType="uint8" description="Trade side">            <validValue name="Buy" description="Buy side">0</validValue>            <validValue name="Sell" description="Sell side">1</validValue>        </enum>    </types>        <!-- 50-level depth snapshot -->    <sbe:message name="Depth50" id="1001" description="50-level depth snapshot">        <field name="ts" id="1" type="timestampType"/>        <field name="seq" id="2" type="sequenceType"/>        <field name="priceExponent" id="3" type="exponentType"/>        <field name="sizeExponent" id="4" type="exponentType"/>        <!-- Reserved IDs: 5-100 for future fields -->        <field name="padding" id="100" type="padding6" description="Padding for 8-byte alignment"/>        <group name="asks" id="200" dimensionType="groupSize16Encoding">            <field name="price" id="1" type="priceType"/>            <field name="size" id="2" type="sizeType"/>        </group>                <group name="bids" id="201" dimensionType="groupSize16Encoding">            <field name="price" id="1" type="priceType"/>            <field name="size" id="2" type="sizeType"/>        </group>                <data name="symbol" id="300" type="varString8"/>    </sbe:message>        <!-- Best bid and ask -->    <sbe:message name="BestBidAsk" id="1002" description="Best bid and ask">        <field name="ts" id="1" type="timestampType"/>        <field name="bid1Price" id="2" type="priceType"/>        <field name="bid1Size" id="3" type="sizeType"/>        <field name="ask1Price" id="4" type="priceType"/>        <field name="ask1Size" id="5" type="sizeType"/>        <field name="priceExponent" id="6" type="exponentType"/>        <field name="sizeExponent" id="7" type="exponentType"/>        <field name="seq" id="8" type="sequenceType"/>        <!-- Reserved IDs: 9-100 for future fields -->        <field name="padding" id="100" type="padding6" description="Padding for 8-byte alignment"/>        <data name="symbol" id="200" type="varString8"/>    </sbe:message>        <!-- Public trade -->    <sbe:message name="Trade" id="1003" description="Public trade">        <field name="priceExponent" id="1" type="exponentType"/>        <field name="sizeExponent" id="2" type="exponentType"/>        <!-- Reserved IDs: 3-100 for future fields -->        <field name="padding" id="100" type="padding6" description="Padding for 8-byte alignment of root block"/>                <group id="200" name="trades" dimensionType="groupSize16Encoding">            <field name="ts" id="1" type="timestampType"/>            <field name="execId" id="2" type="sequenceType"/>            <field name="price" id="3" type="priceType"/>            <field name="size" id="4" type="sizeType"/>            <field name="side" id="5" type="tradeSide"/>            <!-- Reserved IDs: 6-5o for future fields -->            <field name="padding" id="50" type="padding7" description="Padding for 8-byte alignment of group entry"/>        </group>                <data name="symbol" id="300" type="varString8"/>    </sbe:message></sbe:messageSchema>
```

 

### How was your Reading Experience with us?

★

★

★

★

★

Feedback

- SBE Basics Core Features Version Updates & Compatibility Channel Scope Common Message Header SBE XML Template