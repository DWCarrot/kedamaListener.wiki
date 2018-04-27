>`https://118.25.6.33:28443`    服务器端口
>
>`/kedamaListener/PlayerCountRecord`    目录
>
>`?`    查询模式
>
>1.`start=&end=&dest=` 
>
>API:查询记录数据
>
>参数1:记录开始时间,%d{yyyy-MM-dd},默认为1970-01-01
>
>参数2:记录结束时间,%d{yyyy-MM-dd},默认为当天    参数3:返回值的名字，默认为空
>
>返回: json记录对象数组 \$dest\$=[\${"timestamp":\$timestamp, "time":\$time%ISO_OFFSETDATETIME, "onlineNum":\$onlinePlayerNumber, "online":[\$playerName,...],"continuous":\$ifContinuous},...]
>
>2.`list=list&dest=`
>
>API:查询记录列表
>
>参数1:list
>
>参数2:返回值的名字，默认为空
>
>返回: json记录对象数组 \$dest\$=[{"time":\$time,"file":\$file},...]
>
>3.`check=now&dest=`
>
>API:查询当前在线
>
>参数1:now
>
>参数2:返回值的名字，默认为空
>
>返回: json记录对象数组 \$dest\$=\${"timestamp":\$timestamp, "time":\$time%ISO_OFFSETDATETIME, "onlineNum":\$onlinePlayerNumber, "online":[\$playerName,...],"continuous":true} 
>
>Example:  获取2018年4月20日到27日的数据，存储为json数组，数组名`data`
>
>`https://118.25.6.33:28443/kedamaListener/PlayerCountRecord?start=2018-04-20&end=2018-04-27&dest=data`