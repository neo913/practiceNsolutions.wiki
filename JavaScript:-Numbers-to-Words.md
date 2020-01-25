main() {
  let array = [...Array(999).keys()].map(x => x + 1);
  let result = new Array();

  for(let num of array) {

    let str = ""; // Final result

    // Hundred
    str += this.addText(Math.floor(num / 100));
    if(str.length > 0) { str += " Hundred"; }

    // Ten
    if(Math.floor((num % 100) / 10) == 1) {
      switch(num % 100) {
        case 10: str += " Ten"; break;
        case 11: str += " Eleven"; break;
        case 12: str += " Twelve"; break;
        case 13: str += " Thirteen"; break;
        case 14: str += " Fourteen"; break;
        case 15: str += " Fifteen"; break;
        case 16: str += " Sixteen"; break;
        case 17: str += " Seventeen"; break;
        case 18: str += " Eighteen"; break;
        case 19: str += " Nineteen"; break;
        default: break;
      }
    } else {
      switch(Math.floor((num % 100) / 10)) {
        case 2: str += " Twenty"; break;
        case 3: str += " Thirty"; break;
        case 4: str += " Fourty"; break;
        case 5: str += " Fifty"; break;
        case 6: str += " Sixty"; break;
        case 7: str += " Seventy"; break;
        case 8: str += " Eighty"; break;
        case 9: str += " Ninety"; break;
        default: str += ""; break;
      }
      str += this.addText(Math.floor(num % 10));
    }
    str = str.replace(/^[ ]/gm, '');
    result.push(str); // Final result
  }
  console.log(result);
}

addText(num) {
  switch(num) {
    case 0: return ""; break;
    case 1: return " One"; break;
    case 2: return " Two" ; break;
    case 3: return " Three" ; break;
    case 4: return " Four" ; break;
    case 5: return " Five" ; break;
    case 6: return " Six" ; break;
    case 7: return " Seven" ; break;
    case 8: return " Eight" ; break;
    case 9: return " Nine" ; break;
    default: return ""; break;
  }
}