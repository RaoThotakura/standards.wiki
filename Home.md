# Asynchronous Connect API

This API standardizes an AJAX call while separating each task into its javascript form before constructing the URL endpoint and then making a backend call.

Connect=  {   
	
	
	
	submitForm : function(form,config,fields)  {   
		var request=null;
		try  {   
			if(typeof form=="string")  {   
				form=document.getElementById(form);  
			}  
			if(!form)  {   
				return;  
			}  
			fields = (fields) ? fields:  {   }  
			config.action=(config.action)?config.action:form.action;
			config.method=(config.method)?config.method:form.method;
			config.type=(config.type)?config.type:"minipage";
			if(!config.method||config.method.toUpperCase()!="GET")  
			{   
				config.method="POST";  
			}  
			var query=[];
			var field,name,value,options;
			for(var i=0;i<form.elements.length;i++)  {   
				field=form.elements[i];
				name=encodeURIComponent(field.name);
				if (field.disabled || typeof(field.type)=='undefined')  {   
					continue;  
				}  
				switch (field.type.toLowerCase())  
				{   
					case"radio":
					case"checkbox": if(field.checked)  {   
							value=field.value||"on";
							query[query.length]=name+"="+encodeURIComponent(value); 
					}  
					break;
					case"select-one": value="";
						if(field.selectedIndex>-1)  {   
							value=field.options[field.selectedIndex].value;  
						}  
						query[query.length]=name+"="+encodeURIComponent(value);
						break;
					case"select-multiple": options=field.options;
							for(var n=0;n<options.length;n++)  {   
								if(options[n].selected)  {   
									query[query.length]=name+"="+encodeURIComponent(options[n].value);  
								}    
							}  
							break;
					case"text":
					case"textarea":
					case"hidden":
					case"password": query[query.length]=name+"="+encodeURIComponent(field.value);
					default:  
				}    
			}  
			if(config.type=="modalview")  {   
				query[query.length]="view_requested=ModalView";  
			}  
			query[query.length]="dynamic_rand="+Math.random();
			if(config.submitter)  {   
				fields[config.submitter.name]=config.submitter.value  
			}  
			var name;
			for(name in fields)  {   
				query[query.length]=encodeURIComponent(name)+"="+encodeURIComponent(fields[name]);  
			}  
			query=query.join("&");
			if(config.method.toUpperCase()=="GET")  
			{   
				if(config.action.indexOf("?"))  {   
					config.action+="?";  
				}  
				config.action+=query;
				query="";  
			}  
			request=this.send(config.action,  {  
					method : config.method, 
					callback : config.callback,
					query : query, 
					onfail : config.onfail, 
					scope : config.scope, 
					type:config.type});  
		}  catch(e)  {   
			if(config.callback)  {   
					config.callback(false,false,e);  
				}
			}
				
		return request;
	} ,