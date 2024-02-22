The ```struct GNSS_data``` stores all the data collected from single timestamp, but the receiver could be setup for the 

GNSS receivers can be configured in various ways, and some of them may have a limited set of generated messages (sentences). Therefore, there must be a way to determine whether the desired information is available. This method is built into the ultimateGNSSParser library.
Knowing what data we expect, we can check according to the table below which message must occur for the expected information to be available. Some information is available in several different messages. For example, latitude comes in three. These are RMC, GGA and GLL. It is enough that one of these messages occurs and we can read the value of this parameter. If the expected message is present, but the receiver cannot determine the position for various reasons, the specified parameter is often left blank in the NMEA message. Then the corresponding field in the struct GNSS_data also usually contains the value 0.
To make sure that the receiver shows the current position, make sure that the ```pos_status``` field has the 'A' value.

According to the examples from the [main Wiki](https://github.com/kazwilk/ultimateGNSSParser/wiki) page:

```c
const struct GNSS_data *all_GNSS_data;
all_GNSS_data = myGPS.getGNSSData();
if ('A' == all_GNSS_data->pos_status) {
  // position is Active (Valid)
  if (0 < all_GNSS_data->msgs_rcvd[MSG_GST]) {
    // the GST message has occured
    // here is available the standard deviation of latitude error:
        all_GNSS_data->lat_std_dev
  }
} else {
  // position is Void (Invalid)
}
```
The condition ```if ('A' == all_GNSS_data->pos_status)``` is always safe, because the field can be set with value of 'A' only if the position is valid and corresponding message has occured.

| The field occurrence by message type| RMC | GGA | GSA | VTG | GLL | GBS | GST
| :-----: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| uint8_t   UTC_H;                         | $xxRMC | $xxGGA |        |        | $xxGLL | $xxGBS |        |
| uint8_t   UTC_M;                         | $xxRMC | $xxGGA |        |        | $xxGLL | $xxGBS |        |
| uint8_t   UTC_S;                         | $xxRMC | $xxGGA |        |        | $xxGLL | $xxGBS |        |
| uint16_t  UTC_fract;                     | $xxRMC | $xxGGA |        |        | $xxGLL | $xxGBS |        |
| char    pos_status;                      | $xxRMC |        |        |        |        |        |        |
| double  lat;                             | $xxRMC | $xxGGA |        |        | $xxGLL |        |        |
| char    lat_dir;                         | $xxRMC | $xxGGA |        |        | $xxGLL |        |        |
| double  lon;                             | $xxRMC | $xxGGA |        |        | $xxGLL |        |        |
| char    lon_dir;                         | $xxRMC | $xxGGA |        |        | $xxGLL |        |        |
|  uint16_t year;                          | $xxRMC |        |        |        |        |        |        |
|  uint8_t  month;                         | $xxRMC |        |        |        |        |        |        |
|  uint8_t  day;                           | $xxRMC |        |        |        |        |        |        |
|  double   mag_var;                       | $xxRMC |        |        |        |        |        |        |
|  char     var_dir;                       | $xxRMC |        |        |        |        |        |        |
|  char quality;                           |        | $xxGGA |        |        |        |        |        |
|  uint8_t sats;                           |        | $xxGGA |        |        |        |        |        |
|  double alt;                             |        | $xxGGA |        |        |        |        |        |
|  char   a_units;                         |        | $xxGGA |        |        |        |        |        |
|  double undulation;                      |        | $xxGGA |        |        |        |        |        |
|  char   u_units;                         |        | $xxGGA |        |        |        |        |        |
|  char modeMA;                            |        |        | $xxGSA |        |        |        |        |
|  char mode123;                           |        |        | $xxGSA |        |        |        |        |
|  struct PRN_sats prn_sats[PRN_SATS_MAX]; |        |        | $xxGSA |        |        |        |        |
|  double pdop;                            |        |        | $xxGSA |        |        |        |        |
|  double hdop;                            |        | $xxGGA | $xxGSA |        |        |        |        |
|  double vdop;                            |        |        | $xxGSA |        |        |        |        |
|  double speed;                           |        |        |        | $xxVTG |        |        |        |
|  char   speed_ind;                       |        |        |        | $xxVTG |        |        |        |
|  double nautical_speed;                  | $xxRMC |        |        | $xxVTG |        |        |        |
|  char   nautical_speed_ind;              |        |        |        | $xxVTG |        |        |        |
|  double true_track;                      | $xxRMC |        |        | $xxVTG |        |        |        |
|  char   true_track_ind;                  |        |        |        | $xxVTG |        |        |        |
|  double magnetic_track;                  |        |        |        | $xxVTG |        |        |        |
|  char   magnetic_track_ind;              |        |        |        | $xxVTG |        |        |        |
|  char   mode_ind;                        | $xxRMC |        |        | $xxVTG | $xxGLL |        |        |
|  double lat_err;                         |        |        |        |        |        | $xxGBS |        |
|  double lon_err;                         |        |        |        |        |        | $xxGBS |        |
|  double alt_err;                         |        |        |        |        |        | $xxGBS |        |
|  double RMS;                             |        |        |        |        |        |        | $xxGST |
|  double lat_std_dev;                     |        |        |        |        |        |        | $xxGST |
|  double lon_std_dev;                     |        |        |        |        |        |        | $xxGST |
|  double alt_std_dev;                     |        |        |        |        |        |        | $xxGST |

The last field

```c
uint8_t msgs_rcvd [MSG_MAX];
```
is the special field. This table counts the occurrences of the every single NMEA message by its type. The information is available in this way:

```c
const struct GNSS_data *all_GNSS_data;
all_GNSS_data = myGPS.getGNSSData();


all_GNSS_data->msgs_rcvd[ MSG_GSV ]
all_GNSS_data->msgs_rcvd[ MSG_GSA ]
all_GNSS_data->msgs_rcvd[ MSG_RMC ]
all_GNSS_data->msgs_rcvd[ MSG_GGA ]
all_GNSS_data->msgs_rcvd[ MSG_VTG ]
all_GNSS_data->msgs_rcvd[ MSG_GLL ]
all_GNSS_data->msgs_rcvd[ MSG_GBS ]
all_GNSS_data->msgs_rcvd[ MSG_GST ]

```