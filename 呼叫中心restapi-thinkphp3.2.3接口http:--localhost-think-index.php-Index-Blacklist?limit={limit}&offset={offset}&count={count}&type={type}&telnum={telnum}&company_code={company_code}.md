* 请求类型:GET															
* 接口描述:获取黑名单列表															
* 请求内容									
* 	offset:偏移量
* 	limit:一行页数
* 	company_code:所属企业,如果这里为system，表示为系统级的，如果为空代表所有
* 	telnum:根据黑名单号码查询，如果为空代表没有这个条件
* 	type:0呼入限制 1呼出限制 2都限制，如果为空代表没有这个条件
* 	count:表示数据是否包含总条数，语法为count={false|true}默认为false								
* 响应代码									
* 	200:操作成功								
* 响应示例	{								
* 	    "code": 200, 					访问成功200，访问失败400
* 	    "msg": "访问成功", 					访问情况文字
* 	    "count": "4", 							  	
* 	    "items": [						黑名单数组列表
* 	        {								
* 	            "autoid": "2", 								
* 	            "type": "3", 				0呼入限制 1呼出限制 2都限制
* 	            "code": "0", 				全局唯一标识
* 	            "telnum": "13075878518", 			限制号码
* 	            "owner": "admin", 								
* 	            "creator": "admin", 			创建者
* 	            "creatortime": "2018-10-19 15:30:01", 	创建时间
* 	            "lastmodifyer": null, 								
* 	            "modifytime": null, 								
* 	            "memo": "4", 				备忘录
* 	            "iflock": "0", 								
* 	            "company_code": "100088", 			所属企业,如果这里为system，表示为系统级的
* 	            "chanid": null				所属渠道
* 	        }, 								
* 	        {								
* 	            "autoid": "1", 								
* 	            "type": "3", 								
* 	            "code": "0", 								
* 	            "telnum": "13075878516", 								
* 	            "owner": "admin", 								
* 	            "creator": "admin", 								
* 	            "creatortime": "2018-10-19 14:37:15", 								
* 	            "lastmodifyer": null, 								
* 	            "modifytime": null, 								
* 	            "memo": "123", 								
* 	            "iflock": "0", 								
* 	            "company_code": "100088", 								
* 	            "chanid": null								
* 	        }								
* 	    ]								
* 	}								

* ***

* ***

* ***
