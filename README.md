public class ArrayUtility {

    public static void print(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            if (i == arr.length - 1) {
                System.out.print(arr[i]);
            } else {
                System.out.print(arr[i] + ", ");
            }
        }
        System.out.println();
    }

    public static int sum(int[] arr) {
        int total = 0;
        for (int i = 0; i < arr.length; i++) {
            total += arr[i];
        }
        return total;
    }

    public static double average(int[] arr) {
        if (arr.length == 0) {
            return 0.0;
        }
        double avg = (double) sum(arr) / arr.length;
        return Math.round(avg * 100.0) / 100.0;
    }

    public static int minimum(int[] arr) {
        int min = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < min) {
                min = arr[i];
            }
        }
        return min;
    }

    public static int maximum(int[] arr) {
        int max = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }
        return max;
    }

    public static int evenCount(int[] arr) {
        int count = 0;
        for (int num : arr) {
            if (num % 2 == 0) {
                count++;
            }
        }
        return count;
    }

    public static int[] reverseOne(int[] arr) {
        int[] result = new int[arr.length];
        int index = 0;
        for (int i = arr.length - 1; i >= 0; i--) {
            result[index] = arr[i];
            index++;
        }
        return result;
    }

    public static void reverseTwo(int[] arr) {
        int left = 0;
        int right = arr.length - 1;
        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;
            left++;
            right--;
        }
    }

    public static boolean linearSearchInt(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return true;
            }
        }
        return false;
    }

    public static boolean linearSearchString(String[] arr, String target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == null && target == null) {
                return true;
            }
            if (arr[i] != null && arr[i].equals(target)) {
                return true;
            }
        }
        return false;
    }

    public static void multiplyByTwo(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            arr[i] = arr[i] * 2;
        }
    }

    public static void multiplyByN(int[] arr, int n) {
        for (int i = 0; i < arr.length; i++) {
            arr[i] = arr[i] * n;
        }
    }

    public static String toString(int[] arr) {
        String str = "";
        for (int i = 0; i < arr.length; i++) {
            str += arr[i];
            if (i != arr.length - 1) {
                str += ",";
            }
        }
        return str;
    }

    public static boolean twoSum(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i + 1; j < arr.length; j++) {
                if (arr[i] + arr[j] == target) {
                    return true;
                }
            }
        }
        return false;
    }

    public static void shiftRight(int[] arr) {
        if (arr.length <= 1) {
            return;
        }
        int last = arr[arr.length - 1];
        for (int i = arr.length - 1; i > 0; i--) {
            arr[i] = arr[i - 1];
        }
        arr[0] = last;
    }

    public static void shiftLeft(int[] arr) {
        if (arr.length <= 1) {
            return;
        }
        int first = arr[0];
        for (int i = 0; i < arr.length - 1; i++) {
            arr[i] = arr[i + 1];
        }
        arr[arr.length - 1] = first;
    }

    public static void shiftRightNTimes(int[] arr, int n) {
        if (arr.length <= 1) {
            return;
        }
        int shifts = n % arr.length;
        if (shifts < 0) {
            shifts += arr.length;
        }
        for (int i = 0; i < shifts; i++) {
            shiftRight(arr);
        }
    }

    public static void shiftLeftNTimes(int[] arr, int n) {
        if (arr.length <= 1) {
            return;
        }
        int shifts = n % arr.length;
        if (shifts < 0) {
            shifts += arr.length;
        }
        for (int i = 0; i < shifts; i++) {
            shiftLeft(arr);
        }
    }
}
