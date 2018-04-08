## SQL：

#### 置顶
把某一条数据置顶，其余数据依然可以按照时间排序

sql版：
````java
select id from 
  (select id,top,date from tb_paper WHERE paper_name like concat('%','','%') and type in( 1,2,3,4,5,6,7 ))
as p order by 
case when top=1 then top end desc,
case when top=0 then date end asc 
limit 0,13;
````
mybatis版：
````java
<select id="getPaperListByName" resultType="list" resultMap="ResultMapWithBLOBs" parameterType="map">
  select * from
    (select * from tb_paper  
  	<where>
  	  paper_name like concat('%',#{param},'%')
  	    <foreach collection="column" open=" and type in(" close=")" item="type" separator=",">
  		#{type}
  	    </foreach>
  	  )
  	  </where>
  	as p order by 
        case when top=1 then id end desc,case when top=0 then date end 
  	<if test="order == 'desc'">
  	  desc
  	</if>
  	<if test="order == 'asc'">
  	  asc
  	</if>
  	limit #{start},#{num}
  </select>
````
