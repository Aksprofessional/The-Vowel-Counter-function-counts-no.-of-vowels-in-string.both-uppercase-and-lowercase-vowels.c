# The-Vowel-Counter-function-counts-no.-of-vowels-in-string.both-uppercase-and-lowercase-vowels.c

The Vowel Counter: You need to create a function that counts the number of vowels in a given string. Consider both uppercase and lowercase vowels.

sum=0;
let str="amitsharma";
for(let alphabet of str){
    if(alphabet=='a'||alphabet=='e'||alphabet=='i'||alphabet=='o'||alphabet=='u'||alphabet=='A'||alphabet=='E'||alphabet=='I'||alphabet=='O'||alphabet=='U')
     sum=sum+1;
}
console.log(sum);
