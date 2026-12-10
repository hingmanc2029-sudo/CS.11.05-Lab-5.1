public class ArrayUtility {

    public static void print(int[] squad) {
        for (int homie = 0; homie < squad.length; homie++) {
            System.out.print(squad[homie]);
            if (homie < squad.length - 1) {
                System.out.print(", ");
            }
        }
        System.out.println();
    }

    public static int sum(int[] auraPoints) {
        int totalRizz = 0;
        for (int vibe : auraPoints) {
            totalRizz += vibe;
        }
        return totalRizz;
    }

    public static double average(int[] midGrades) {
        if (midGrades.length == 0) {
            return 0.0;
        }
        double rawVibe = (double) sum(midGrades) / midGrades.length;
        if (rawVibe >= 0) {
            return (int) (rawVibe * 100 + 0.5) / 100.0;
        } else {
            return (int) (rawVibe * 100 - 0.5) / 100.0;
        }
    }

    public static int minimum(int[] lowkeyNumbers) {
        int smolVibe = lowkeyNumbers[0];
        for (int npc = 1; npc < lowkeyNumbers.length; npc++) {
            if (lowkeyNumbers[npc] < smolVibe) {
                smolVibe = lowkeyNumbers[npc];
            }
        }
        return smolVibe;
    }

    public static int maximum(int[] goatedList) {
        int mainCharacter = goatedList[0];
        for (int bro = 1; bro < goatedList.length; bro++) {
            if (goatedList[bro] > mainCharacter) {
                mainCharacter = goatedList[bro];
            }
        }
        return mainCharacter;
    }

    public static int evenCount(int[] vibeCheck) {
        int validCount = 0;
        for (int drip : vibeCheck) {
            if (drip % 2 == 0) {
                validCount++;
            }
        }
        return validCount;
    }

    public static int[] reverseOne(int[] unoCard) {
        int[] plotTwist = new int[unoCard.length];
        for (int fam = 0; fam < unoCard.length; fam++) {
            plotTwist[fam] = unoCard[unoCard.length - 1 - fam];
        }
        return plotTwist;
    }

    public static void reverseTwo(int[] timeline) {
        for (int flip = 0; flip < timeline.length / 2; flip++) {
            int placeholder = timeline[flip];
            timeline[flip] = timeline[timeline.length - 1 - flip];
            timeline[timeline.length - 1 - flip] = placeholder;
        }
    }

    public static boolean linearSearchInt(int[] chat, int targetRizz) {
        for (int msg : chat) {
            if (msg == targetRizz) {
                return true;
            }
        }
        return false;
    }

    public static boolean linearSearchString(String[] groupChat, String tea) {
        for (String yap : groupChat) {
            if (yap != null && yap.equals(tea)) {
                return true;
            }
            if (yap == null && tea == null) {
                return true;
            }
        }
        return false;
    }

    public static void multiplyByTwo(int[] glowUp) {
        for (int flex = 0; flex < glowUp.length; flex++) {
            glowUp[flex] *= 2;
        }
    }

    public static void multiplyByN(int[] stonks, int multiplier) {
        for (int grind = 0; grind < stonks.length; grind++) {
            stonks[grind] *= multiplier;
        }
    }

    public static String toString(int[] lore) {
        String receipts = "";
        for (int chapter = 0; chapter < lore.length; chapter++) {
            receipts += lore[chapter];
            if (chapter < lore.length - 1) {
                receipts += ",";
            }
        }
        return receipts;
    }

    public static boolean twoSum(int[] besties, int goalVibe) {
        for (int duoOne = 0; duoOne < besties.length; duoOne++) {
            for (int duoTwo = duoOne + 1; duoTwo < besties.length; duoTwo++) {
                if (besties[duoOne] + besties[duoTwo] == goalVibe) {
                    return true;
                }
            }
        }
        return false;
    }

    public static void shiftRight(int[] playlist) {
        if (playlist.length <= 1) {
            return;
        }
        int lastBanger = playlist[playlist.length - 1];
        for (int track = playlist.length - 1; track > 0; track--) {
            playlist[track] = playlist[track - 1];
        }
        playlist[0] = lastBanger;
    }

    public static void shiftLeft(int[] queue) {
        if (queue.length <= 1) {
            return;
        }
        int firstUp = queue[0];
        for (int spot = 0; spot < queue.length - 1; spot++) {
            queue[spot] = queue[spot + 1];
        }
        queue[queue.length - 1] = firstUp;
    }

    public static void shiftRightNTimes(int[] rotation, int spins) {
        if (rotation.length <= 1) {
            return;
        }
        int realSpins = spins % rotation.length;
        for (int loop = 0; loop < realSpins; loop++) {
            shiftRight(rotation);
        }
    }

    public static void shiftLeftNTimes(int[] cycle, int yeets) {
        if (cycle.length <= 1) {
            return;
        }
        int realYeets = yeets % cycle.length;
        for (int turn = 0; turn < realYeets; turn++) {
            shiftLeft(cycle);
        }
    }
}
