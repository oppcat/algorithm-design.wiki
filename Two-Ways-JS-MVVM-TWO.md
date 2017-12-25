Original JavaScript

function DataBinder(object_id) {
    var pubSub = {
       callback: {},
       on: function (msg,callback) {
           this.callbacks[msg] = this.callbacks[msg] || [];
           this.callbacks[msg].push(callback);
       },
        publish: function (msg) {
            this.callbacks[msg] = this.callbacks[msg] || [];
            for ( var i = 0; len =  this.callbacks.length; i < len ; i++ ) {
                this.callbacks[msg][i].apply(this,arguments);
            }
        }
    },

    data_attr = "data-bind-" + object_id,
    message = object_id + ":change",

    changeHandler = function (evt) {
        var target = evt.target || evt.srcElement, //for ie8
        prop_name = target.getAttribute(data_attr);
        if( prop_name && prop_name !== "") {
            pubSub.publish(message,prop_name,target.value);
        }
    };

    //监听变化并代理到PubSub
    if (document.addEventListener) {
        document.addEventListener("change",changeHandler,false);
    } else {
        document.attachEvent("onchange",changeHandler);
    }

    //PubSub将变化传播到所有绑定元素    
    pubSub.on(message,function (vet,prop_name,new_val) {
        var elements = document.querySelectorAll("[" + data_attr + "=" +prop_name +tah_name);
        for ( var i = 0,len = elements.length; i <len; i ++) {
            var element = elements[i];
            tag_name = element.tagName.toLowerCase();
            if ( tag_name === 'input' ||
                 tag_name === 'textarea' ||
                 tag_name === 'select') {
                    element.value = new_val;
                 } else {
                    element.innerHTML = new_val;
                 }
        }
        
    });
    return pubSub;
}

//在model的设置器中   

function User(uid) {
    //...

    user = {
        //...
        set: function (attr_name, val) {
            this.attribute[attr_name] = val;
            //使用“publish”方法  
            binder.publish(uid + ":change", attr_name, val, this);
        }
    }

    //...
}    


reference http://www.html-js.com/article/Study-of-twoway-data-binding-JavaScript-talk-about-JavaScript-every-day