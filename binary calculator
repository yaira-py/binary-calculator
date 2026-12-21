def binary_to_deci(binary_str):
    return int(binary_str,2)
def decimal_to_binary(decimal_num):
    return bin(decimal_num)[2:]

def cal():
    print('binary calculator')
    print('='*39)

    bin1= input('enter first binary number: ')
    bin2=input('enter second binary number: ')
    print('\nselect operation:')
    print('+,-,*,/')
    operation=input('choice: ').strip()
    try:
        dec1=binary_to_deci(bin1)
        dec2=binary_to_deci(bin2)
        if operation == '+':
            dec_result= dec1+dec2
        elif operation == '-':
            dec_result= dec1-dec2
        elif operation == '*':
            dec_result= dec1*dec2
        elif operation == '/':
            if dec2==0:
                print('\n error: cannot diveded by zero')
                return
            dec_result= dec1//dec2
        else:
            print('invalid operation selected')
            return
        bin_result=decimal_to_binary(dec_result)
        if dec_result>=0 :
          bin_result=decimal_to_binary(dec_result)

        else:
          bin_result='-'+decimal_to_binary(abs(dec_result))
          print('\n'+'='*25)
          print(f'binary result: {bin_result}')
          print(f'decimal result: {dec_result}')
          print('='*25)

    except ValueError:
        print('\n error: invalid input, pls enter 0s and 1s only')

if __name__=='__main__':
    cal()
