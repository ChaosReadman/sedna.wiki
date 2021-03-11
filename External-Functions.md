* UUID   
sudo apt install libboost-all-dev  
cd to make folder  
~/sedna/examples/api/externalUUID  
make  

sudo mkdir /usr/local/sedna/lib  
cp uuid.so to /usr/local/sedna/lib  

=== XQuery Sample ===  

`declare function se:uuid() as xs:string external;`  
`let $a := se:uuid()`  

`return`  
`<result>`  
`{$a}`  
`</result>`  

=== output ===  
`<result>58e45af8-372e-4acc-95e9-191e2722617b</result>`  
