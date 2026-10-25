> **Historical research:** These original notes are preserved below. For the current VGA-only SpideyNet implementation, use [Verified game layout](Verified-Game-Layout) and [Legacy research and corrections](Legacy-Research). Actor records are 50 bytes; the native count is a 16-bit word. The older 48-byte/header interpretation is superseded.

# Spiderman layout
```xml
<Structures>
  <Structure Name="Spiderman" AutoFill="0" AutoCreate="1" DefaultHex="0" AutoDestroy="0" DoNotSaveLocal="0" RLECompression="1" AutoCreateStructsize="4096">
    <Elements>
      <Element Offset="0" Vartype="Byte" Bytesize="1" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="1" Vartype="Byte" Bytesize="1" Description="Keys" DisplayMethod="Hexadecimal"/>
      <Element Offset="2" Vartype="Byte" Bytesize="1" Description="Back X" DisplayMethod="Hexadecimal"/>
      <Element Offset="3" Vartype="Byte" Bytesize="1" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="4" Vartype="Byte" Bytesize="1" Description="Back Y" DisplayMethod="Hexadecimal"/>
      <Element Offset="5" Vartype="Byte" Bytesize="1" Description="Facing" DisplayMethod="Hexadecimal"/>
      <Element Offset="6" Vartype="Byte" Bytesize="1" Description="Character" DisplayMethod="Hexadecimal"/>
      <Element Offset="7" Vartype="Array of byte" Bytesize="4" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="11" Vartype="Byte" Bytesize="1" RLECount="3" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="14" Vartype="Byte" Bytesize="1" Description="Walking?" DisplayMethod="Hexadecimal"/>
      <Element Offset="15" Vartype="Byte" Bytesize="1" RLECount="4" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="19" Vartype="Array of byte" Bytesize="4" Description="Sprite Data" DisplayMethod="Hexadecimal"/>
      <Element Offset="23" Vartype="Byte" Bytesize="1" Description="Unknown" DisplayMethod="Hexadecimal"/>
      <Element Offset="24" Vartype="Byte" Bytesize="1" Description="Speed in air" DisplayMethod="Hexadecimal"/>
      <Element Offset="25" Vartype="Byte" Bytesize="1" Description="Horizontal Direction" DisplayMethod="Hexadecimal"/>
      <Element Offset="26" Vartype="Byte" Bytesize="1" Description="Vertical Direction" DisplayMethod="Hexadecimal"/>
      <Element Offset="27" Vartype="Byte" Bytesize="1" RLECount="21" DisplayMethod="Hexadecimal"/>
    </Elements>
  </Structure>
</Structures>
```