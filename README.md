//printellements
class printallvaluesinaGivenNumber{
public static void main(String[]args){
    int arr[]={1,2,3,4,5,6,7,8,9};
    for(int i=0;i<arr.length;i++){
        System.out.print(arr[i]+" ");
    }
}


//sumofElemnts
class sumofallElelmentsinaGivenArray{
    public static void main(String[]args){
    int arr[]={1,2,3,4,5,6,7,8,9,};
    int sum=0;
    for(int i=0;i<arr.length;i++){
     sum=sum+arr[i];
    }
    System.out.print(sum);
 }
}


//sumofEvenNumbers
class sumofEvenNumbersinaGivenArray{
    public static void main(String[]args){
        int arr[]={1,2,3,4,5,6,7,8,9};
        int sum=0;
        for(int i=0;i<arr.length;i++){
            if(arr[i]%2==0){
              sum=sum+arr[i];
            }
        }
        System.out.print(sum);
    }
}


//sumofOddNumbers
 class sumofOddNumbersinaGivenArray{
    public static void main(String[]args){
        int arr[]={1,2,3,4,5,6,7,8,9,};
        int sum=0;
        for(int i=0;i<arr.length;i++){
            if(arr[i]%2!=0){
            sum=sum+arr[i];
            }
        }
        System.out.print(sum);
    }
 }


//sumofEvenIndexNumbers
 class sumofEvenIndexElementsinaGivenArray{
    public static void main(String[]args){
        int arr[]={1,2,3,4,5,6,7,8,9,};
        int sum=0;
        for(int i=0;i<arr.length;i++){
            if(i%2==0){
                sum=sum+arr[i];
        }
        System.out.println(sum);
    }
 }
}
