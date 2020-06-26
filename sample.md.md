# Listening to Bluetooth

How to acquire data from any HR sensor.

## Sample

```Java
@Override
public void onCharacteristicChanged(BluetoothGatt gatt, BluetoothGattCharacteristic characteristic) {
    super.onCharacteristicChanged(gatt, characteristic);
    if (characteristic.getUuid().equals(HR_MEASUREMENT)) {
        byte[] data = characteristic.getValue();
        int hrFormat = data[0] & 0x01;
        boolean sensorContact = true;
        final boolean contactSupported = !((data[0] & 0x06) == 0);
        if( contactSupported ) {
            sensorContact = ((data[0] & 0x06) >> 1) == 3;
        }
        int energyExpended = (data[0] & 0x08) >> 3;
        int rrPresent = (data[0] & 0x10) >> 4;
        final int hrValue = (hrFormat == 1 ? data[1] + (data[2] << 8) : data[1]) & (hrFormat == 1 ? 0x0000FFFF : 0x000000FF);
        if( !contactSupported && hrValue == 0 ){
            // note does this apply to all sensors, also 3rd party
            sensorContact = false;
        }
        final boolean sensorContactFinal = sensorContact;
        int offset = hrFormat + 2;
        int energy = 0;
        if (energyExpended == 1) {
            energy = (data[offset] & 0xFF) + ((data[offset + 1] & 0xFF) << 8);
            offset += 2;
        }
        final ArrayList<Integer> rrs = new ArrayList<>();
        if (rrPresent == 1) {
            int len = data.length;
            while (offset < len) {
                int rrValue = (int) ((data[offset] & 0xFF) + ((data[offset + 1] & 0xFF) << 8));
                offset += 2;
                rrs.add(rrValue);
            }
        }
    }
}
```

## Links

- [Bluetooth GATTCharacteristici reference](https://www.bluetooth.com/xml-viewer/?src=https://www.bluetooth.com/wp-content/uploads/Sitecore-Media-Library/Gatt/Xml/Characteristics/org.bluetooth.characteristic.heart_rate_measurement.xml)

- [Bluetooth reference](https://www.bluetooth.com/wp-content/uploads/Sitecore-Media-Library/Gatt/Xml/Characteristics/org.bluetooth.characteristic.heart_rate_measurement.xml)

- [Bluetooth reference for Arduino](https://learn.adafruit.com/bluefruit-nrf52-feather-learning-guide/custom-hrm)

