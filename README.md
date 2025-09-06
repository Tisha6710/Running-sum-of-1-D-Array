# Running-sum-of-1-D-Array
class Solution {
    public int[] runningSum(int[] nums) {
        int[] result = new int[nums.length]; // answer store karne ke liye array
        int sum = 0; // running sum ke liye variable

        for (int i = 0; i < nums.length; i++) {
            sum = sum + nums[i]; // current element add karo
            result[i] = sum;     // running sum ko result array me store karo
        }

        return result; // final running sum array return karo
    }
}
