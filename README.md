result = []

def divider(a, b):
    if a < b:
        raise ValueError()
    if b > 100:
        raise IndexError()
    return a / b #если ошибок нет,то выводится ответ деления


data = {10: 2, 2: 5, "123": 4, 18: 0, "[]": 15, 8: 4} #ошибки 2:5,"123",18:0,[]

try:
    for key in data:
        try: #
            res = divider(key, data[key])
            result.append(res)

        except (ValueError, IndexError, TypeError, ZeroDivisionError) as error:
            print(f"error {key}: {type(error).__name__}: {error}")
except Exception as error:
            print(f"Unforseen error: {key}")

print(result)
