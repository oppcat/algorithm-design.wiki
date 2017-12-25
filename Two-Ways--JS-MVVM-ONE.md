JQuery:

// 规定被选元素要触发的事件。
// $(selector).trigger(event, [param1, param2, ...])  
// on() 方法在被选元素及子元素上添加一个或多个事件处理程序。
// $(selector).on(event, childSelector, data, function)
// $(selector).each(function (index, element))
// .is(selector)


function DataBinder(object_id) {
    var pubSub = jQuery({});
    var data_attr = "bind-"+object_id,message = object_id +":change";
    jQuery(document).on("change", "[data-" + data_attr + "]", function (evt) {
       var input = jQuery(this);
       //triger event with params View  to js
        pubSub.triger(message,[$input.data(data_attr),$input.val()]);
    });

    // js to view
    pubSub.on(message,function(evt,prop_name,new_val){
        jQuery("[data-"+data_attr+"="+prop_name+"]").each(function({
            var $bounds = jQuery(this);
            if( $bounds.is("input,text area,select")){
                $bounds.val(new_val);
            } else {
                $bounds.html(new_val);
            }
        }));
    });
    return pubSub;
}


function User(uid) {
    var binder = new DataBinder(uid);

    user = {
        attributes: {},
        set : function (attr_name,val) {
            this.attributes[attr_name] = val;
            binder.triger(uid+":change",[attr_name,val,this]);
        },
        get: function (attr_name) {
            return this.attributes[attr_name];
        },
        _binder : binder
    };

    binder.on(uid+":change",function (vet,attr_name,new_val,initiator) {
        if(initiator !== user) {
            user.set(attr_name,new_val);
        }
    })
}

//JavaScript

var user = new User(123);
user.set("name", "Wolfgang");

//html

<input type="number" data-bind-123="name" />   

reference http://www.html-js.com/article/Study-of-twoway-data-binding-JavaScript-talk-about-JavaScript-every-day