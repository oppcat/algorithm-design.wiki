Array.prototype.contains = function ( needle ) {
  for (i in this) {
    if (this[i] == needle) return true;
  }
  return false;
}

var numberFactory = function(min,max) {
    return parseInt(Math.random()*(max-min+1)+min,10);
}


var adaptor = function(array,index,min,max){
   var  randomNum = numberFactory(min,max);
    if ( !array.contains(randomNum))
    {
       array[index] = randomNum;
    } else 
    {
      randomNum = numberFactory(min,max);
      adaptor(array,index,min,max);
    } 
}

 var fPSss = function(n,min,max){  
    if ( max - min +1 < n){
        var output = '  range ' + min +' to ' + max+' can not produce arry length '+n;
        console.log(output)
        return;
    }
    var array = new Array(n);
    for (var i =0 ; i < n; i++) 
    {
        adaptor(array,i,min,max);
    }
    return array;
 };

fPSss(4,2,4);
fPSss(4,2,5);
fPSss(4,2,6);