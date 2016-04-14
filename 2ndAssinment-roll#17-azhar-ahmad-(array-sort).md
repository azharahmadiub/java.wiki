/*
 * To change this template, choose Tools | Templates
 * and open the template in the editor.
 */
package first;

/**
 *
 * @author sarwar
 */
public class ArraySort {
      public int[] arr;
    
    public ArraySort(int[] a){
            this.arr=a;
    }
    public void display(){
        System.out.println("\narray is as under");
        for(int i=0;i<this.arr.length;i++)
        {
            System.out.print(this.arr[i] + "  ");
        }
    }
    public void sort()
    {
       
        for(int i=0;i<arr.length;i++)
        { for(int j=i+1;j<arr.length;j++)
        {
            int temp;
            if(arr[i]>arr[j])
            {
                temp=arr[i];
                arr[i]=arr[j];
                arr[j]=temp;
            }
        }
        }
    }

  
    public static void main(String[] args) {
    int[] a={1,3,2,88,12,6,7,8,9,10};
    ArraySort arrobj=new ArraySort(a);
    arrobj.display();
    arrobj.sort();
    arrobj.display();
    }
}
