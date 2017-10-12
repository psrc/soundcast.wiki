PSRC has begun testing running SoundCast in the Amazon cloud. SoundCast was installed as described in this wiki and the 2014 LODEs based inputs were used. We needed to install Visual Studio 2015 on the cloud instance to make it work because of the Daysim .Net version.

The table below describes some of the findings.

| *Estimated Annual Cost with 200 runs per year* | *Price per Run* | *Hourly Price* | *Runtime (hours)* | *Server/Instance Type*                      |
|------------------------------------------------|-----------------|----------------|-------------------|---------------------------------------------|
| $8,000                                         | $ 40            | $2.86          | 14                | 4 PSRC Servers being replaced every 4 years |
| $ 7,506                                        | $ 38            | $1.53          | 24.5              | c4.4xlarge                                  |
| $ 7,200                                        | $ 36            | $1.80          | 20                | r4.4xlarge                                  |
| $ 6,939                                        | $ 35            | $ 1.50         | 23.07             | c3.4xlarge                                  |
| $ 10,080                                       | $ 50            | $ 3.60         | 14                | r4.8xlarge                                  |
| $ 18,432                                       | $ 92            | 6.14           | 15                | m4.16xlarge                                      
|
| $ 18,432                                       | $ 92            | 6.14           | 15                | m4.16xlarge                                      

