int i = 1;

class MyTask extends TimerTask {

public void run() {

        if (mGattCharacteristics != null) {
            if (mGattCharacteristics.size() > 3) {
                // for(int i=1;i<4;i++) {
                if (i == 5) i = 1;
                BluetoothGattCharacteristic characteristic;
                if (i == 1) {
                    characteristic =
                            mGattCharacteristics.get(3).get(0);
                } else {
                    characteristic =
                            mGattCharacteristics.get(6).get(i-1);
                }
                Log.e("count", i + "");
                i = i + 1;
                final int charaProp = characteristic.getProperties();
                if ((charaProp | BluetoothGattCharacteristic.PROPERTY_READ) > 0) {
                    // If there is an active notification on a characteristic, clear
                    // it first so it doesn't update the data field on the user interface.
                    if (mNotifyCharacteristic != null
                            && mBluetoothLeService != null) {
                        mBluetoothLeService.setCharacteristicNotification(
                                mNotifyCharacteristic, false);
                        mNotifyCharacteristic = null;
                    }
                    if (mBluetoothLeService != null) {
                        mBluetoothLeService.readCharacteristic(characteristic);
                    }
                }
                if ((charaProp | BluetoothGattCharacteristic.PROPERTY_NOTIFY) > 0) {
                    mNotifyCharacteristic = characteristic;
                    if (mBluetoothLeService != null) {
                        mBluetoothLeService.setCharacteristicNotification(
                                characteristic, true);
                    }
                }
            }
        }
    }

}