# convert
import requests

class CurrencyConverter:
    def __init__(self):
        self.rates = {}
        self.update_rates()
    
    def update_rates(self):
        try:
            response = requests.get('https://api.exchangerate-api.com/v4/latest/USD')
            self.rates = response.json()['rates']
            print("Курсы обновлены!")
        except:
            print("Ошибка подключения. Используются базовые курсы.")
            self.rates = {'USD': 1.0, 'EUR': 0.85, 'RUB': 75.0}
    
    def convert(self, amount, from_curr, to_curr):
        if from_curr not in self.rates or to_curr not in self.rates:
            return "Неизвестная валюта"
        
        usd_amount = amount / self.rates[from_curr]
        converted = usd_amount * self.rates[to_curr]
        return round(converted, 2)

def main():
    converter = CurrencyConverter()
    
    while True:
        print("\n=== Конвертер валют ===")
        print("Доступные валюты:", list(converter.rates.keys()))
        
        try:
            amount = float(input("Сумма: "))
            from_curr = input("Из валюты: ").upper()
            to_curr = input("В валюту: ").upper()
            
            result = converter.convert(amount, from_curr, to_curr)
            print(f"{amount} {from_curr} = {result} {to_curr}")
            
        except ValueError:
            print("Ошибка ввода!")
        
        if input("\nПродолжить? (y/n): ").lower() != 'y':
            break

if __name__ == "__main__":
    main()
